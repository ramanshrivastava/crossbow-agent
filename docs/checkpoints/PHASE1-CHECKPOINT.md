# Phase 1 Checkpoint: Foundation

**Goal**: Build a single-agent security scanner with LLM integration and function calling

**Estimated Time**: 10-12 hours

---

## 🎯 Learning Objectives

After completing Phase 1, you will understand:

1. **LLM API Integration**
   - How to call OpenAI/Claude/Gemini APIs
   - Model selection and configuration
   - API authentication and error handling

2. **Function Calling Pattern**
   - How LLMs decide which tool to use
   - Function signature design
   - Parameter validation and error handling

3. **Basic Agent Architecture**
   - ReAct pattern (Reasoning + Acting)
   - Tool execution loops
   - Conversation memory

4. **CLI Design**
   - User input handling
   - Streaming vs batch responses
   - Error reporting

---

## ✅ Completion Criteria

### Technical Requirements

**Must Have**:
- [ ] Successful LLM API integration (at least one provider)
- [ ] Working function calling for 1 tool (nmap)
- [ ] CLI that accepts user input
- [ ] Agent can complete simple task: "Scan 192.168.1.1"
- [ ] Error handling for common failures

**Nice to Have**:
- [ ] Support for multiple LLM providers
- [ ] Retry logic for API failures
- [ ] Pretty-printed output
- [ ] Logging for debugging

### Knowledge Check

Answer these questions without looking at docs:

1. **What is function calling and why is it important for agents?**
   <details>
   <summary>Answer</summary>
   Function calling allows LLMs to interact with external tools/APIs in a structured way. Instead of just generating text, the LLM can call functions with properly formatted parameters, enabling agents to take actions in the real world.
   </details>

2. **What are the 3 steps of the ReAct pattern?**
   <details>
   <summary>Answer</summary>
   1. Thought: Agent reasons about what to do
   2. Action: Agent executes a tool/function
   3. Observation: Agent sees the result and continues
   </details>

3. **Why do we need to validate tool outputs before sending back to the LLM?**
   <details>
   <summary>Answer</summary>
   - Large outputs can overflow context window
   - Error messages need formatting
   - Malicious content should be sanitized
   - Cost optimization (fewer tokens = lower cost)
   </details>

---

## 🛠️ Implementation Guide

### Step 1: LLM API Setup (2 hours)

**Task**: Create basic LLM wrapper

```python
# llm.py
import openai

class LLMClient:
    def __init__(self, model="gpt-4o-mini", api_key=None):
        self.model = model
        self.client = openai.OpenAI(api_key=api_key)

    def chat(self, messages, tools=None):
        """Send chat request to LLM"""
        response = self.client.chat.completions.create(
            model=self.model,
            messages=messages,
            tools=tools if tools else None,
            tool_choice="auto" if tools else None
        )
        return response

# Test it
if __name__ == "__main__":
    llm = LLMClient()
    messages = [{"role": "user", "content": "Hello!"}]
    response = llm.chat(messages)
    print(response.choices[0].message.content)
```

**Validation**:
- [ ] Can send message and get response
- [ ] Error handling for invalid API key
- [ ] Works with environment variable for API key

**Common Issues**:
- "API key not found" → Set OPENAI_API_KEY in environment
- "Rate limit error" → Add retry logic with exponential backoff
- "Model not found" → Check model ID spelling

---

### Step 2: Function Calling (3 hours)

**Task**: Implement function calling for nmap tool

```python
# tools.py
import subprocess

def nmap_scan(target: str, args: str = "-p 1-1000") -> str:
    """
    Run nmap scan on target.

    Args:
        target: IP address or hostname to scan
        args: Additional nmap arguments (default: scan ports 1-1000)

    Returns:
        Scan results as string
    """
    try:
        command = f"nmap {args} {target}"
        result = subprocess.run(
            command,
            shell=True,
            capture_output=True,
            text=True,
            timeout=60
        )
        return result.stdout
    except subprocess.TimeoutExpired:
        return "Error: Scan timed out after 60 seconds"
    except Exception as e:
        return f"Error: {str(e)}"

# Function schema for LLM
NMAP_SCHEMA = {
    "type": "function",
    "function": {
        "name": "nmap_scan",
        "description": "Run nmap network scanner on a target",
        "parameters": {
            "type": "object",
            "properties": {
                "target": {
                    "type": "string",
                    "description": "IP address or hostname to scan (e.g., '192.168.1.1' or 'example.com')"
                },
                "args": {
                    "type": "string",
                    "description": "Additional nmap arguments (e.g., '-p 80,443' for specific ports)",
                    "default": "-p 1-1000"
                }
            },
            "required": ["target"]
        }
    }
}

# Test tool directly
if __name__ == "__main__":
    result = nmap_scan("scanme.nmap.org", "-F")
    print(result)
```

**Validation**:
- [ ] Tool runs successfully from Python
- [ ] Error handling works (try invalid target)
- [ ] Timeout prevents hanging scans
- [ ] Function schema is valid JSON

**Common Issues**:
- "nmap not found" → Install nmap: `sudo apt-get install nmap`
- "Permission denied" → Some nmap scans need sudo (use safe args first)
- "Host seems down" → Try with `-Pn` flag

---

### Step 3: Agent Loop (3 hours)

**Task**: Implement ReAct pattern agent

```python
# agent.py
from llm import LLMClient
from tools import nmap_scan, NMAP_SCHEMA
import json

class SecurityAgent:
    def __init__(self):
        self.llm = LLMClient(model="gpt-4o-mini")
        self.tools = {
            "nmap_scan": nmap_scan
        }
        self.tool_schemas = [NMAP_SCHEMA]
        self.conversation = []

    def run(self, user_input: str, max_iterations=5):
        """Run agent with ReAct loop"""
        # Add user message
        self.conversation.append({
            "role": "user",
            "content": user_input
        })

        for i in range(max_iterations):
            print(f"\n=== Iteration {i+1} ===")

            # Get LLM response
            response = self.llm.chat(
                messages=self.conversation,
                tools=self.tool_schemas
            )

            message = response.choices[0].message

            # Check if done (no tool calls)
            if not message.tool_calls:
                print(f"\nAgent: {message.content}")
                self.conversation.append({
                    "role": "assistant",
                    "content": message.content
                })
                break

            # Execute tool calls
            self.conversation.append(message)

            for tool_call in message.tool_calls:
                function_name = tool_call.function.name
                arguments = json.loads(tool_call.function.arguments)

                print(f"Calling tool: {function_name}")
                print(f"Arguments: {arguments}")

                # Execute tool
                tool_function = self.tools[function_name]
                result = tool_function(**arguments)

                print(f"Result: {result[:200]}...")  # Print first 200 chars

                # Add tool result to conversation
                self.conversation.append({
                    "role": "tool",
                    "tool_call_id": tool_call.id,
                    "content": result
                })
        else:
            print("\nMax iterations reached!")

        return self.conversation

# Test agent
if __name__ == "__main__":
    agent = SecurityAgent()
    agent.run("Scan scanme.nmap.org for open ports")
```

**Validation**:
- [ ] Agent calls nmap tool
- [ ] Agent sees tool result
- [ ] Agent responds to user with findings
- [ ] Max iterations prevents infinite loops

**Expected Output**:
```
=== Iteration 1 ===
Calling tool: nmap_scan
Arguments: {'target': 'scanme.nmap.org', 'args': '-F'}
Result: Starting Nmap 7.80 ( https://nmap.org )...

=== Iteration 2 ===
Agent: The scan found the following open ports on scanme.nmap.org:
- Port 22/tcp: SSH
- Port 80/tcp: HTTP
...
```

**Common Issues**:
- Tool not called → Check function schema matches tool signature
- JSON decode error → LLM returned malformed arguments (add error handling)
- Infinite loop → Decrease max_iterations or improve stop condition

---

### Step 4: CLI Interface (2 hours)

**Task**: Build command-line interface

```python
# cli.py
import sys
from agent import SecurityAgent

def main():
    print("🔒 Security Agent v0.1")
    print("=" * 50)

    agent = SecurityAgent()

    if len(sys.argv) > 1:
        # Command-line argument mode
        task = " ".join(sys.argv[1:])
        agent.run(task)
    else:
        # Interactive mode
        print("\nType your security task (or 'quit' to exit):")
        while True:
            user_input = input("\n> ").strip()

            if user_input.lower() in ['quit', 'exit', 'q']:
                print("Goodbye!")
                break

            if not user_input:
                continue

            agent.run(user_input)

if __name__ == "__main__":
    main()
```

**Validation**:
- [ ] Works with command-line args: `python cli.py "scan example.com"`
- [ ] Works in interactive mode: `python cli.py`
- [ ] Handles quit commands
- [ ] Handles empty input gracefully

**Usage**:
```bash
# One-shot mode
$ python cli.py "Scan 192.168.1.1"

# Interactive mode
$ python cli.py
> Scan scanme.nmap.org
[agent runs...]
> What ports were found?
[agent responds...]
> quit
Goodbye!
```

---

## 🧪 Testing Your Implementation

### Test 1: Basic Functionality

```bash
$ python cli.py "Scan scanme.nmap.org"
```

**Expected**:
- Agent calls nmap tool
- Scan completes successfully
- Agent reports open ports

**Pass Criteria**: At least 1 open port found and reported

---

### Test 2: Error Handling

```bash
$ python cli.py "Scan 999.999.999.999"
```

**Expected**:
- Agent attempts scan
- Tool returns error message
- Agent reports error to user (doesn't crash)

**Pass Criteria**: Graceful error message, no stack trace

---

### Test 3: Multi-Turn Conversation

```bash
$ python cli.py
> Scan scanme.nmap.org
> What was the most interesting port you found?
> Why is that port interesting?
```

**Expected**:
- First query: Performs scan
- Second query: Analyzes previous results (without rescanning)
- Third query: Provides reasoning

**Pass Criteria**: Agent remembers previous scans

---

### Test 4: Invalid Input

```bash
$ python cli.py "Make me a sandwich"
```

**Expected**:
- Agent recognizes this isn't a security task
- Politely declines or asks for clarification

**Pass Criteria**: Doesn't error, handles gracefully

---

## 📊 Self-Assessment Rubric

Rate yourself on each criterion (1-5):

| Criterion | 1 (Poor) | 3 (Good) | 5 (Excellent) |
|-----------|----------|----------|---------------|
| **Code Quality** | Doesn't work | Works, some bugs | Clean, robust |
| **Error Handling** | Crashes on errors | Catches some errors | Comprehensive handling |
| **Understanding** | Copied code | Understand most | Can explain all |
| **Testing** | Didn't test | Tested basics | Tested edge cases |
| **Documentation** | No comments | Some comments | Well-documented |

**Target Score**: 15+ / 25 to proceed to Phase 2

---

## 🐛 Common Problems & Solutions

### Problem: "Function not called"

**Symptoms**: LLM responds with text instead of calling tool

**Debug Steps**:
1. Check tool schema is included in API call
2. Verify schema matches function signature exactly
3. Print raw LLM response to see what it's doing
4. Try more explicit user instructions: "Use the nmap_scan tool to scan X"

**Solution**: Usually schema mismatch or unclear function description

---

### Problem: "JSON parsing error"

**Symptoms**: `json.loads(arguments)` fails

**Debug Steps**:
1. Print `tool_call.function.arguments` raw
2. Check for common issues: single vs double quotes, escaped characters
3. Add try/except around JSON parsing
4. Ask LLM for simpler arguments

**Solution**: Add robust JSON parsing with fallback

```python
try:
    arguments = json.loads(tool_call.function.arguments)
except json.JSONDecodeError as e:
    print(f"JSON parse error: {e}")
    print(f"Raw arguments: {tool_call.function.arguments}")
    continue  # Skip this tool call
```

---

### Problem: "Context too long"

**Symptoms**: API error about token limit

**Debug Steps**:
1. Print conversation length: `len(str(self.conversation))`
2. Check tool outputs (nmap can be verbose!)
3. Implement output truncation
4. Clear old messages from conversation

**Solution**: Truncate large tool outputs

```python
MAX_OUTPUT_LENGTH = 2000

result = tool_function(**arguments)
if len(result) > MAX_OUTPUT_LENGTH:
    result = result[:MAX_OUTPUT_LENGTH] + "\n... (truncated)"
```

---

## 🎓 Bonus Challenges

Want to go deeper? Try these extensions:

### Challenge 1: Add Second Tool

**Task**: Add `curl` tool for web requests

**Why**: Practice function calling with different parameter types

**Difficulty**: ⭐⭐☆☆☆ (2/5)

---

### Challenge 2: Streaming Responses

**Task**: Stream LLM responses as they generate

**Why**: Better UX for long responses

**Difficulty**: ⭐⭐⭐☆☆ (3/5)

**Hint**: Use `stream=True` in API call

---

### Challenge 3: Multi-Provider Support

**Task**: Support OpenAI AND Claude

**Why**: Learn provider abstraction

**Difficulty**: ⭐⭐⭐⭐☆ (4/5)

**Hint**: Create base class with provider implementations

---

## 📚 Additional Resources

### Documentation
- [OpenAI Function Calling Guide](https://platform.openai.com/docs/guides/function-calling)
- [Claude Tool Use](https://docs.anthropic.com/claude/docs/tool-use)
- [ReAct Paper](https://arxiv.org/abs/2210.03629)

### Example Code
- [LangChain Tools](https://github.com/langchain-ai/langchain/tree/master/libs/langchain/langchain/tools)
- [Function Calling Examples](https://github.com/openai/openai-cookbook/tree/main/examples)

### Videos
- [Building LLM Agents (DeepLearning.AI)](https://www.deeplearning.ai/short-courses/functions-tools-agents-langchain/)

---

## ✅ Checkpoint Complete!

Once you've:
- [ ] Built working single-agent system
- [ ] Passed all 4 tests
- [ ] Scored 15+ on self-assessment
- [ ] Can explain concepts without docs

**You're ready for Phase 2: Tool System!** 🚀

---

**Next**: [Phase 2 Checkpoint](./PHASE2-CHECKPOINT.md) - Building comprehensive tool library
