#  Chatbot Service - README

A simple rule-based chatbot service built with C# that responds to predefined user messages and provides guidance on cybersecurity topics.

---

##  Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Project Structure](#project-structure)
- [Usage](#usage)
- [API Reference](#api-reference)
- [Customization](#customization)
- [Examples](#examples)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

---

##  Overview

**Chatbot Service** is a lightweight C# class library that provides a simple rule-based chatbot. It matches user messages against a predefined dictionary of responses and returns the appropriate reply. If no match is found, it returns a default fallback message guiding users toward cybersecurity topics like **Password**, **Phishing**, and **Safe Browsing**.

This project is ideal for:
- Learning C# fundamentals
- Prototyping chatbot logic
- Integrating into console apps, web APIs, or desktop applications
- Cybersecurity awareness tools

---

##  Features

-  Simple dictionary-based response matching
-  Case-insensitive message matching (optional enhancement)
-  Fallback message for unrecognized input
-  Static method for easy access without instantiation
-  Null/empty input validation
-  Lightweight — no external dependencies
-  Easy to extend with new responses

---

##  Requirements

| Requirement | Version |
|-------------|---------|
| .NET SDK | 6.0 or higher (works with .NET Framework 4.7.2+) |
| C# | 8.0 or higher |
| IDE | Visual Studio 2022, VS Code, or Rider |

---

##  Installation

### Option 1: Clone the Repository

```bash
git clone https://github.com/yourusername/chatbot-service.git
cd chatbot-service
```

### Option 2: Add as a Project Reference

1. Copy the `Services/BotMessages.cs` file into your project
2. Add the namespace reference in your code:
```csharp
using Project.Services;
```

### Option 3: NuGet (if published)

```bash
dotnet add package Project.Services
```

---

##  Project Structure

```
June2026/
│
├── Services/
│   └── BotMessages.cs          # Chatbot logic
│
├── Program.cs                  # Console entry point (optional)
│
├── README.md                   # This file
│
└── Project.csproj              # Project configuration
```

### `BotMessages.cs` Structure

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace Project.Services
{
    public class BotMessages
    {
        private static readonly Dictionary<string, string> _responses;
        
        public static string GetResponse(string message)
        {
            // Response logic here
        }
    }
}
```

---

##  Usage

### Basic Usage

```csharp
using Project.Services;

string userMessage = "hy";
string botResponse = BotMessages.GetResponse(userMessage);
Console.WriteLine(botResponse);
// Output: Hello! how are you
```

### Console Chat Loop

```csharp
using Project.Services;

class Program
{
    static void Main()
    {
        Console.WriteLine("Chatbot: Hello! Type 'exit' to quit.\n");
        
        while (true)
        {
            Console.Write("You: ");
            string input = Console.ReadLine();
            
            if (string.IsNullOrWhiteSpace(input)) continue;
            if (input.ToLower() == "exit") break;
            
            string response = BotMessages.GetResponse(input);
            Console.WriteLine($"Bot: {response}\n");
        }
    }
}
```

### Web API Usage (ASP.NET Core)

```csharp
[ApiController]
[Route("api/[controller]")]
public class ChatController : ControllerBase
{
    [HttpPost]
    public IActionResult SendMessage([FromBody] ChatRequest request)
    {
        string response = BotMessages.GetResponse(request.Message);
        return Ok(new { userMessage = request.Message, botResponse = response });
    }
}

public class ChatRequest
{
    public string Message { get; set; }
}
```

### Windows Forms Usage

```csharp
private void btnSend_Click(object sender, EventArgs e)
{
    string userMessage = txtUserInput.Text;
    if (string.IsNullOrWhiteSpace(userMessage)) return;
    
    lstChat.Items.Add($"You: {userMessage}");
    lstChat.Items.Add($"Bot: {BotMessages.GetResponse(userMessage)}");
    txtUserInput.Clear();
}
```

---

##  API Reference

### `BotMessages.GetResponse(string message)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `message` | `string` | The user's input message |

| Return | Type | Description |
|--------|------|-------------|
| Response | `string` | The bot's reply or fallback message |

### Predefined Responses

| User Message | Bot Response |
|--------------|--------------|
| `hy` | Hello! how are you |
| `I am good and yourself?` | i am also good, what can i assists you with? |
| `I am not good` | I am sorry to hear that, is there anything i can do to help you? |

### Fallback Response

```
Sorry, I don't understand. Try asking about Password, Phishing, or Safe Browsing.
```

---

## Customization

### Adding New Responses

Edit the `_responses` dictionary in `BotMessages.cs`:

```csharp
private static readonly Dictionary<string, string> _responses = new Dictionary<string, string>
{
    {"hy", "Hello! how are you"},
    {"I am good and yourself?", "i am also good, what can i assists you with?"},
    {"I am not good", "I am sorry to hear that, is there anything i can do to help you?"},
    
    //  Add new responses here
    {"password", "Use strong passwords with at least 12 characters, including symbols and numbers."},
    {"phishing", "Never click suspicious links. Verify sender emails before responding."},
    {"safe browsing", "Always check for HTTPS in URLs and avoid downloading from untrusted sites."}
};
```

### Case-Insensitive Matching

To make matching case-insensitive, use this improved version:

```csharp
public static string GetResponse(string message)
{
    if (string.IsNullOrEmpty(message))
        return "Please say something!";
    
    // Exact match first
    if (_responses.TryGetValue(message, out string response))
        return response;
    
    // Case-insensitive match
    var key = _responses.Keys.FirstOrDefault(k => 
        k.Equals(message, StringComparison.OrdinalIgnoreCase));
    
    if (key != null)
        return _responses[key];
    
    return "Sorry, I don't understand. Try asking about Password, Phishing, or Safe Browsing.";
}
```

### Loading Responses from a File

For larger response sets, load from JSON:

```csharp
using System.Text.Json;

private static Dictionary<string, string> LoadResponses(string path)
{
    string json = File.ReadAllText(path);
    return JsonSerializer.Deserialize<Dictionary<string, string>>(json);
}
```

**`responses.json`:**
```json
{
  "hy": "Hello! how are you",
  "password": "Use strong passwords with at least 12 characters."
}
```

---

##  Examples

### Example 1: Console Application

```csharp
using Project.Services;

Console.WriteLine("Chatbot: Hi! Type 'exit' to quit.\n");

while (true)
{
    Console.Write("You: ");
    string input = Console.ReadLine();
    
    if (input?.ToLower() == "exit") break;
    
    Console.WriteLine($"Bot: {BotMessages.GetResponse(input)}\n");
}
```

**Output:**
```
Chatbot: Hi! Type 'exit' to quit.

You: hy
Bot: Hello! how are you

You: I am good and yourself?
Bot: i am also good, what can i assists you with?

You: exit
```

### Example 2: Clean Formatted Output

```csharp
string userMessage = "hy";
string botResponse = BotMessages.GetResponse(userMessage);

Console.WriteLine("┌─────────────────────────────┐");
Console.WriteLine($"│ You: {userMessage,-22} │");
Console.WriteLine($"│ Bot: {botResponse,-22} │");
Console.WriteLine("└─────────────────────────────┘");
```

---

##  Troubleshooting

### Error: `CS1529: A using clause must precede all other elements`

**Cause:** `using` directives are placed after the namespace or class declaration.

**Fix:** Move all `using` statements to the top of the file:

```csharp
//  Correct
using System;
using System.Collections.Generic;

namespace Project.Services
{
    public class BotMessages { }
}
```

```csharp
//  Wrong
namespace Project.Services
{
    using System;  // Error
    public class BotMessages { }
}
```

### Error: `CS1061: Dictionary does not contain a definition for 'Contians'`

**Cause:** Typo — `Contians` instead of `ContainsKey`.

**Fix:** Use `ContainsKey`:

```csharp
if (responses.ContainsKey(message)) { ... }
```

### Error: Bot always returns fallback message

**Cause:** Case sensitivity. `"hy"` ≠ `"Hy"` ≠ `"HY"`.

**Fix:** Use case-insensitive matching (see [Customization](#customization)).

### Error: `NullReferenceException` when passing `null`

**Fix:** Add null validation:

```csharp
if (string.IsNullOrWhiteSpace(message))
    return "Please say something!";
```

---

##  Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-response`)
3. Commit your changes (`git commit -m 'Add phishing response'`)
4. Push to the branch (`git push origin feature/new-response`)
5. Open a Pull Request

### Coding Standards

- Use PascalCase for method names (`GetResponse`)
- Use camelCase for parameters (`message`)
- Keep methods small and focused
- Add XML documentation comments for public APIs

---

##  License

This project is licensed under the **MIT License**.

```
MIT License

Copyright (c) 2026 [Your Name]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

---

##  Contact

- **Author:** Baloyi Mpho Cedric
- **Email:** Baloyicedric37@gmail.com
- **GitHub:** [@BaloyiMpho](https://github.com/BaloyiMpho)

---

##  Acknowledgments

- Built with  in C#
- Inspired by cybersecurity awareness initiatives
- Thanks to all contributors

---

** If you find this project useful, please give it a star!**
```

Save this as `README.md` in the root of your project folder (`C:\Users\BALOYI MPHO\June2026\README.md`).

Would you like me to:
- 🎨 Create a shorter/minimal README version?
- 📸 Add placeholder sections for screenshots?
- 🌍 Add a specific language (e.g., South African context for cybersecurity awareness)?
- 🔧 Add CI/CD or GitHub Actions badges?
