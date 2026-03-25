# Agent Toolchain Health Scoring & Routing Gate

This utility continuously computes a health score for each agent toolchain (tool + contract + latency/error profile + risk flags) and routes tasks to the highest-scoring viable option—while explicitly refusing any toolchain below a configurable safety/quality threshold.

## Features
- Computes health scores based on toolchain metrics
- Routes tasks to the best available toolchain
- Rejects toolchains below safety thresholds
- Configurable via JSON input

## Installation

```bash
pip install argparse json
```

## Usage

```bash
python3 main.py --help
```

## Example

```bash
python3 main.py --config config.json
```

## Input Configuration

The tool expects a JSON configuration file with the following structure:

```json
{
  "toolchains": [
    {
      "name": "toolchain1",
      "tool_call_contract_ids": ["contract1", "contract2"],
      "threshold": 0.7
    },
    {
      "name": "toolchain2",
      "tool_call_contract_ids": ["contract3", "contract4"],
      "threshold": 0.8
    }
  ]
}
```

## Output

The tool outputs the best toolchain for the given task based on health scores and thresholds. If no toolchain meets the threshold, it returns a failure message.

## Example Output

```json
{
  "status": "success",
  "toolchain": {
    "name": "Toolchain A",
    "tool_call_contract_ids": ["contract1", "contract2"],
    "threshold": 0.5,
    "health": {
      "success_rate": 0.85,
      "error_rate": 0.1,
      "latency": 150,
      "score": 0.78
    }
  },
  "score": 0.78
}
```

Or if no toolchain meets the threshold:

```json
{
  "status": "failure",
  "message": "No toolchain meets the safety threshold"
}
```