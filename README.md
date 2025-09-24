# Cloud

Cloud is a platform that provides access to computing resources over the internet such as **serverless computing, storage, networking, and compute services**.  
- Cloud providers own massive datacenters.  
- Users can access services on-demand based on requirements.  
- Provides high scalability.  

---

# Azure Cloud

Azure is Microsoft’s cloud platform launched in **2010**.  
- Offers **18 categories** and **200+ services**.  
- Common use cases: app development, testing, hosting, VM creation, collecting and storing metrics.  
- Example storage service: **Azure Blob Storage** (optimized for massive unstructured data).  

### Azure Services

#### Compute
- **Virtual Machines (VMs)**  
- **Cloud Services**  
- **Service Fabric** (for microservices)  
- **Azure Functions** (serverless compute)  

#### Networking
- **Azure CDN**: Delivers high-bandwidth content.  
- **ExpressRoute**: Extends on-premises networks into Azure through private connections.  
- **Virtual Networks**: Allow resources to communicate with each other.  
- **Azure DNS**: Host DNS domains in Azure.  

#### Storage
- **Disk Storage**: Used with Azure VMs.  
- **Blob Storage**: Optimized for large amounts of unstructured data (text/binary).  
- **File Storage**: Managed storage, accessible via SMB protocol.  
- **Queue Storage**: Provides message queuing for distributed workloads.  

---

# Azure Resources

Azure resources are service objects (like VMs, SQL databases, etc.) that represent the lifecycle of services.  
- Each resource is represented as a **JSON object** with properties like `type`, `apiVersion`, `name`, and `location`.  
- A resource **cannot exist without a Resource Group (RG)**.  

---

# Resource Groups (RG)

Resource Groups are logical containers for Azure resources.  
- They group related resources by:  
  - **Type**: e.g., `sql-rg` for SQL resources, `web-rg` for web apps.  
  - **Lifecycle**: e.g., `myapp-dev-rg` (dev environment), `myapp-prod-rg` (production).  
  - **Department name**  
  - **Billing or location (region)**  

### Key Points
- Each resource must belong to exactly **one Resource Group**.  
- An RG has a **location** (used to store metadata). Resources inside can be in different regions.  
- Resources can be **moved between RGs**.  
- RGs **cannot be nested**.  

---

# Azure Resource Manager (ARM)

Azure Resource Manager is the **management layer** for all resources and resource groups.  
- Interfaces: **Portal, REST API, PowerShell, CLI, SDKs**.  
- Provides a **unified language** for managing resources.  
- Controls **access, deployment, and management** of all services.  

---

# Azure Functions

Azure Functions are **serverless compute services** that execute small pieces of code in response to events.  
- Triggered automatically when an event occurs.  
- Scales automatically and runs only when needed.  
- Supports multiple languages (C#, Java, Python, etc.).  
- Independent of the main application’s language and architecture.  

### Example Use Case
- Automatically send a welcome email when a user signs up.  

### Why not include inside the main app?
- Avoids **tight coupling**.  
- Enhances **scalability**.  
- Improves **maintainability and performance**.  
- Functions should remain **isolated**.  

---

## Example Code: Azure Function Sending Email

```csharp
using System.Net.Mail;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Azure.WebJobs;
using Microsoft.Azure.WebJobs.Extensions.Http;
using Microsoft.AspNetCore.Http;

public static class SimpleEmailFunction
{
    [FunctionName("SimpleEmail")] // Function name
    public static IActionResult Run(
        [HttpTrigger(AuthorizationLevel.Function, "get", "post")] HttpRequest req)
    {
        string to = req.Query["to"];
        string name = req.Query["name"];

        MailMessage mail = new MailMessage("youremail@example.com", to);
        mail.Subject = "Hello from Azure Function";
        mail.Body = $"Hi {name}, this is a simple email.";

        SmtpClient smtp = new SmtpClient("smtp.example.com", 587);
        smtp.Credentials = new System.Net.NetworkCredential("a@abc.com", "pwd");
        smtp.EnableSsl = true;
        smtp.Send(mail);

        return new OkObjectResult("Email sent.");
    }
}
```

# Function App

An Azure Function = a single unit of execution.

A Function App = container that groups multiple functions together.

This grouping provides:
- Shared context
- Easier management
- Efficient scaling
