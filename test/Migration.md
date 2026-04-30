111
# 🚀 Project Alpha Onboarding Hub

Welcome to the central documentation for Project Alpha.

## 📌 Quick Links
* [🔥 Service Health](https://dev.azure.com/...)
* [📊 Power BI Dashboard](https://powerbi.com/...)
* [📄 API Documentation](https://swagger.io/...)

:::info
**💡 Tip:** Use Mermaid diagrams to visualize architecture dynamically.
:::

## 🏗️ System Architecture
```mermaid
graph LR
    A[User] -->|HTTPS| B(Azure App Service)
    B --> C{Azure SQL}
    C -->|Replicates| D[DR Region]
```

## 📋 Team Members & Roles
| Name | Role | Status |
| :--- | :--- | :--- |
| Alex | Product Owner | 🟢 |
| Maria | Lead Engineer | 🔵 |

## 🛠️ Key Work Items
```wiql
SELECT [System.Id], [System.Title] FROM WorkItems WHERE [System.TeamProject] = 'Alpha' AND [System.State] = 'Active'
```

## 🎥 Demonstration
![Architecture Diagram](https://your-image-url.png)
