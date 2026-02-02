# SecureGPT - AI Chat with Privacy-First Message Sanitization

A secure chat application that automatically sanitizes messages using local Ollama before sending them to OpenRouter AI models, ensuring privacy and data protection.

## 🚀 Features

- **Model Selection**: Choose from various OpenRouter AI models
- **Message Sanitization**: Automatic redaction of sensitive information using local Ollama
- **Privacy-First**: Sensitive data never leaves your local network
- **Real-time Chat**: Interactive chat interface with message history
- **Confirmation Flow**: Review sanitized messages before sending

## 🏗️ Architecture

```
User Message → Ollama (Local) → Sanitization → Confirmation → OpenRouter → Response
```

1. **User Input**: Type message in the chat interface
2. **Local Sanitization**: Ollama processes message locally to remove sensitive info
3. **Confirmation**: User reviews original vs sanitized message
4. **AI Chat**: Sanitized message sent to OpenRouter for AI response
5. **Display**: Response shown in chat history

## 📋 Prerequisites

- Node.js 16+ and npm
- Ollama installed and running locally
- OpenRouter API key

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd securegpt
   ```

2. **Install dependencies**
   ```bash
   npm run install-all
   ```

3. **Set up environment variables**
   ```bash
   cp env.example .env
   # Edit .env with your actual values
   ```

4. **Start Ollama**
   ```bash
   # Make sure Ollama is running with your preferred model
   ollama run deepseek-r1:latest
   ```

## ⚙️ Configuration

Create a `.env` file in the root directory:

```env
OPENROUTER_API_KEY=sk-your-openrouter-api-key
OLLAMA_MODEL=deepseek-r1:latest
PORT=3001

### Getting OpenRouter API Key

1. Visit [OpenRouter](https://openrouter.ai/)
2. Sign up and get your API key
3. Add it to the `.env` file

### Ollama Models

The default model is `deepseek-r1:latest`, but you can use any model you have installed:

```bash
# List available models
ollama list

# Run a specific model
ollama run codellama
```

## 🚀 Running the Application

### Development Mode (Both Frontend & Backend)

```bash
npm run dev
```

This starts:
- Backend on http://localhost:3001
- Frontend on http://localhost:5173

### Production Mode

```bash
# Build frontend
npm run build

# Start production server
npm start
```

## 📁 Project Structure

```
securegpt/
├── backend/
│   ├── routes/
│   │   ├── chat.js          # Chat completion endpoint
│   │   ├── models.js         # Model fetching endpoint
│   │   ├── sanitize.js       # Message sanitization endpoint
│   │   └── config.js         # Configuration management endpoint
│   ├── utils/
│   │   └── configLoader.js   # Configuration loading utility
│   ├── server.js             # Express server
│   └── package.json
├── config/
│   ├── prompts.json          # Prompts and AI configuration
│   └── README.md             # Configuration documentation
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── ChatBox.jsx           # Chat display
│   │   │   ├── ConfirmationModal.jsx # Sanitization confirmation
│   │   │   ├── MessageInput.jsx      # Message input
│   │   │   └── ModelSelector.jsx     # Model selection
│   │   ├── App.jsx           # Main app component
│   │   ├── main.jsx          # React entry point
│   │   └── index.css         # Tailwind styles
│   ├── package.json
│   └── vite.config.js
├── .env                      # Environment variables
└── package.json             # Root package.json
```

## 🔌 API Endpoints

### Backend Routes

- `GET /api/models` - Fetch available OpenRouter models
- `POST /api/sanitize` - Sanitize message using local Ollama
- `POST /api/chat` - Send sanitized message to OpenRouter

### Frontend Routes

- `/` - Main chat interface
- All API calls are proxied to backend

## 🎯 Usage

1. **Select Model**: Choose an AI model from the dropdown
2. **Type Message**: Enter your message in the text area
3. **Review Sanitization**: Check the sanitized version in the modal
4. **Confirm & Send**: Approve the sanitized message to proceed
5. **Get Response**: View the AI response in the chat

## 🔒 Security Features

- **Local Processing**: Sensitive data processed locally via Ollama
- **No Data Storage**: Messages are not stored on the server
- **API Key Protection**: OpenRouter API key only accessible on backend
- **Input Validation**: All inputs are validated and sanitized

## 🐛 Troubleshooting

### Common Issues

1. **Ollama Connection Error**
   - Ensure Ollama is running: `ollama serve`
   - Check if the model is installed: `ollama list`

2. **OpenRouter API Error**
   - Verify your API key in `.env`
   - Check OpenRouter service status

3. **Port Conflicts**
   - Change PORT in `.env` if 3001 is occupied
   - Update Vite proxy in `frontend/vite.config.js`

### Debug Mode

Enable detailed logging by setting environment variables:

```bash
DEBUG=* npm run dev
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

MIT License - see LICENSE file for details

## 🙏 Acknowledgments

- [OpenRouter](https://openrouter.ai/) for AI model access
- [Ollama](https://ollama.ai/) for local AI processing
- [Tailwind CSS](https://tailwindcss.com/) for styling
- [React](https://reactjs.org/) for the frontend framework 