# Welcome to the Groq Kotlin SDK Wiki! 🚀

## Overview
The Groq Kotlin SDK is a powerful, type-safe, and easy-to-use library that provides Kotlin Multiplatform (KMP) support for interacting with the Groq API. Whether you're building Android, iOS, or multiplatform applications, this SDK offers a seamless way to integrate Groq's lightning-fast AI models into your Kotlin projects.

## Features

- **Full API Coverage**: Complete implementation of Groq's API endpoints
- **Kotlin Multiplatform**: Works on Android, iOS, JVM, and other KMP targets
- **Coroutine Support**: Built with Kotlin coroutines for asynchronous operations
- **Type Safety**: Leverages Kotlin's type system for better code safety
- **Modern Architecture**: Clean, maintainable, and testable codebase
- **Comprehensive Documentation**: Detailed guides and examples

## Quick Links

- [Getting Started](https://github.com/shiv207/groq-kotlin-sdk#-getting-started)
- [API Reference](https://github.com/shiv207/groq-kotlin-sdk#-api-reference)
- [Examples](https://github.com/shiv207/groq-kotlin-sdk#-examples)
- [Model Guide](https://github.com/shiv207/groq-kotlin-sdk#-available-models)
- [Contributing](https://github.com/shiv207/groq-kotlin-sdk/blob/main/CONTRIBUTING.md)
- [License](https://github.com/shiv207/groq-kotlin-sdk/blob/main/LICENSE)

## Table of Contents

1. [Installation](#installation)
2. [Basic Usage](#basic-usage)
3. [Authentication](#authentication)
4. [Available Models](#available-models)
5. [Advanced Features](#advanced-features)
6. [Error Handling](#error-handling)
7. [Contributing](#contributing)
8. [License](#license)

## Installation

Add the dependency to your project:

```kotlin
// For multiplatform projects
kotlin {
    sourceSets {
        val commonMain by getting {
            dependencies {
                implementation("com.indiedev:groq-kotlin-sdk:1.0.0")
            }
        }
    }
}

// For Android projects
dependencies {
    implementation("com.indiedev:groq-kotlin-sdk:1.0.0")
}
Basic Usage
kotlin
val groqClient = GroqClient.create {
    apiKey = "your-api-key"
    enableLogging = true
}

// Simple text completion
val completion = groqClient.createCompletion(
    model = GroqModel.LLAMA_3_3_70B_VERSATILE,
    prompt = "Explain quantum computing in simple terms"
)

// Chat completion
val chatResponse = groqClient.createChatCompletion(
    model = GroqModel.LLAMA_3_3_70B_VERSATILE,
    messages = listOf(
        ChatMessage(role = MessageRole.SYSTEM, content = "You are a helpful assistant."),
        ChatMessage(role = MessageRole.USER, content = "Hello!")
    )
)
```
Available Models
Production Models
Llama 3.3 70B (llama-3.3-70b-versatile) - Most capable model, great for complex tasks
Llama 3.1 8B (llama-3.1-8b-instant) - Fast and efficient for simpler tasks
Gemma 2 9B (gemma2-9b-it) - Optimized for code generation and understanding
Preview Models
Kimi K2 (kimi-k2-instruct) - MoE model with strong reasoning capabilities
Qwen 3 32B (qwen-3-32b) - Advanced reasoning and multilingual support
Llama 3.1 70B (llama-3.1-70b-versatile) - Previous generation versatile model
Contributing
We welcome contributions! Please see our [Contributing Guide](vscode-file://vscode-app/Applications/Windsurf.app/Contents/Resources/app/extensions/windsurf/CONTRIBUTING.md) for more details on how to get started.

License
This project is licensed under the MIT License - see the [LICENSE](vscode-file://vscode-app/Applications/Windsurf.app/Contents/Resources/app/extensions/windsurf/LICENSE) file for details.

📫 Need Help? Open an issue or start a discussion in the [GitHub repository](https://github.com/shiv207/groq-kotlin-sdk).

⭐ Star the Repository if you find this project useful!