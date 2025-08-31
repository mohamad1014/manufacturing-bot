# Manufacturing Bot

A Python project leveraging [LangChain](https://github.com/langchain-ai/langchain), [Vibe Coding](https://github.com/vibe-coding/vibe), and Azure Cloud Services to automate manufacturing workflows and enhance productivity.

## Features

- Conversational AI using LangChain
- Workflow automation with Vibe Coding
- Scalable deployment on Azure Cloud
- Integration with Azure Cognitive Services

## Prerequisites

- Python 3.8+
- Azure account
- API keys for Azure Cognitive Services

## Installation

```bash
git clone https://github.com/mohamad1014/manufacturing-bot.git
cd manufacturing-bot
pip install -r requirements.txt
```

## Configuration

Set your Azure credentials in a `.env` file:

```env
AZURE_API_KEY=your_api_key
AZURE_ENDPOINT=your_endpoint
```

## Usage

```bash
python main.py
```

## Project Structure

```
manufacturing-bot/
├── main.py
├── README.md
├── requirements.txt
└── src/
```

## Contributing

Pull requests are welcome. For major changes, open an issue first.

## License

MIT License