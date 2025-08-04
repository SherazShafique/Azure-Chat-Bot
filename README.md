# Azure AI Chatbot

A Blazor Server application that integrates with Azure OpenAI to provide a chat interface for interacting with AI models.

## Project Structure

- `AzureAIChatbot.Core/` - Core domain models and interfaces
- `AzureAIChatbot.Infrastructure/` - Service implementations and external integrations
- `AzureAIChatbot.Web/` - Blazor Server web application

## Prerequisites

- .NET 8.0 SDK or later
- Azure OpenAI service account with API access
- Visual Studio 2022 or Visual Studio Code with C# extensions

## Configuration

1. Clone the repository
2. Navigate to the project directory
3. Create a copy of `AzureAIChatbot.Web/appsettings.Development.json` and name it `appsettings.Development.local.json`
4. Update the following settings in `appsettings.Development.local.json`:
   ```json
   {
     "AzureOpenAI": {
       "Endpoint": "YOUR_AZURE_OPENAI_ENDPOINT",
       "Key": "YOUR_AZURE_OPENAI_KEY"
     }
   }
   ```

## Running the Application

1. Open a terminal in the project directory
2. Navigate to the web project:
   ```bash
   cd AzureAIChatbot.Web
   ```
3. Run the following commands:
   ```bash
   dotnet restore
   dotnet run
   ```
4. Open your browser and navigate to `https://localhost:5001` or `http://localhost:5000`

## Features

- Real-time chat interface with Azure OpenAI
- Message history display
- Loading indicators for API calls
- Error handling and user feedback
- Responsive design

## Development

- The application uses Blazor Server for real-time communication
- Azure OpenAI integration is handled through the `AzureOpenAIService`
- Chat interface is implemented as a Blazor component
- Styling is done using CSS in `wwwroot/css/site.css`

## Security

- API keys are stored in configuration files
- Development configuration files are excluded from source control
- HTTPS is enabled by default
- Antiforgery protection is implemented

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details. 