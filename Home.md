## ChatSessionManager Wiki# 

# Overview
 **ChatHistoryManager  **is a robust and scalable solution designed to store and query chat history data for AI applications. This repository contains the core components necessary to seamlessly integrate chat session storage into your AI-driven applications. It supports multiple implementations, including Azure AI Search and Cosmos DB.

## Features
* Efficient Data Storage: Store chat sessions in a structured format.

* Easy Retrieval: Query and retrieve chat sessions quickly.

* Scalability: Designed to handle large volumes of chat data.

* Extensible: Easily integrate with various AI frameworks and tools.

* Secure: Ensure data integrity and security.

* Multiple Implementations: Leverage different backends like Azure AI Search and Cosmos DB to suit your needs.

Getting Started
To get started with the ChatHistoryManager, follow these steps:
1. Clone the Repository 
  * git clone https://github.com/yourusername/ChatSessionManager.git
2. Install dependencies
  * cd ChatSessionManager 
  * dotnet restore
3. Configuration
   * Set up your configuration files to include your Azure Cosmos DB and AI Search credentials.
4. Build and Run 
  * dotnet build
  * dotnet run

# Implementation Details
### ChatHistoryManager supports two main implementations:

1. Azure AI Search

    Utilizes Azure AI Search for efficient data querying.

    Constructor: [FromKeyedServices(nameof(AzureAISearchChatHistoryDataService))] IChatHistoryDataService dataService

2. Cosmos DB

   Utilizes Azure Cosmos DB for scalable and reliable data storage.

   Constructor: [FromKeyedServices(nameof(CosmosChatHistoryDataService))] IChatHistoryDataService dataService

## Contribution Guidelines
We welcome contributions! Please follow these steps:

Fork the repository.

Create a new branch (git checkout -b feature-branch).

Commit your changes (git commit -m 'Add some feature').

Push to the branch (git push origin feature-branch).

Open a Pull Request.

License
This project is licensed under the MIT License - see the [LICENSE](https://github.com/muatassim/ChatSessionManager/blob/main/LICENSE ) file for details.



