# Local AI Weather Agent

A conversational AI assistant built with [Ollama](https://ollama.com/) (llama3.1) that can look up the current temperature for any city using the [Open-Meteo](https://open-meteo.com/) geocoding and forecast APIs. No API keys required.

## Demo

[![Local AI Weather Agent Demo](https://img.youtube.com/vi/5rIgUnnWGPc/0.jpg)](https://youtu.be/5rIgUnnWGPc)

## How It Works

1. The user types a message in the terminal.
2. If the message is weather-related, llama3.1 calls the `get_temperature` tool with the city name.
3. `get_temperature` fetches coordinates from the Open-Meteo Geocoding API, then passes them to the Open-Meteo Forecast API to retrieve the current temperature in °F.
4. The result is fed back into the conversation and the model responds naturally.
5. For non-weather messages, the model responds conversationally without invoking any tools.

## Project Structure

```
local-ai-weather-agent/
├── local-ai-weather-agent.ipynb   # Main notebook
├── requirements.txt               # Python dependencies
└── README.md
```

## Prerequisites

- Python 3.9+
- [Ollama](https://ollama.com/) installed and running locally
- llama3.1 pulled in Ollama

```bash
ollama pull llama3.1
```

## Installation

```bash
# Clone the repo
git clone https://github.com/your-username/local-ai-weather-agent.git
cd local-ai-weather-agent

# Install dependencies
pip install -r requirements.txt
```

## Usage

Open `local-ai-weather-agent.ipynb` in Jupyter and run all cells. A chat prompt will appear in the output of the last cell.

```
You: What's the weather in Tokyo?
AI: The current temperature in Tokyo is 88.4°F.

You: What about Chicago?
AI: It's currently 72.1°F in Chicago.

You: bye
Goodbye!
```

Type `exit`, `quit`, or `bye` to end the session.

## APIs Used

| API | Purpose | Auth Required |
|-----|---------|---------------|
| [Open-Meteo Geocoding](https://geocoding-api.open-meteo.com/) | City name → coordinates | No |
| [Open-Meteo Forecast](https://api.open-meteo.com/) | Coordinates → temperature | No |
