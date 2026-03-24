# DevOps Demo - Coming Soon Website (.NET)

A professional ASP.NET Core web application for a coming soon page with a countdown to Friday, March 21, 2026.

## Features

- Modern gradient background (Blue to Red transition)
- Live countdown timer (days, hours, minutes, seconds)
- Feature showcase cards (Cloud Automation, Real-time Analytics, Enterprise Security, Multi-Cloud Support)
- Email subscription form for notifications
- Social media links (Twitter, LinkedIn, GitHub, Discord)
- Responsive design with glass-morphism UI effects
- Cross-browser compatible

## Application Files

```
d:\test\
├── Program.cs           # ASP.NET Core application entry point
├── DevOpsDemo.csproj    # Project configuration (.NET 3.1)
├── web.config           # IIS configuration
├── wwwroot/
│   └── index.html       # HTML page with embedded CSS and JavaScript
├── README.md            # This file
└── publish/             # Published application (generated after publish)
```

## Prerequisites

- .NET 3.1 SDK or higher (download from https://dotnet.microsoft.com/download)
- IIS with .NET Core Module installed on Windows Server/Windows 10+

## Local Testing

1. Navigate to the project directory:
   ```
   cd d:\test
   ```

2. Run the application:
   ```
   dotnet run
   ```

3. Open your browser and navigate to http://localhost:5000

## Deploying to IIS

### Step 1: Publish the Application

The application has already been published to `d:\test\publish\`. If you need to republish:

```powershell
dotnet publish -c Release -o publish
```

### Step 2: Configure IIS

1. **Open IIS Manager** (Press Windows+R, type `inetmgr`, press Enter)

2. **Create a new Application Pool** (if not exists):
   - Right-click "Application Pools" → "Add Application Pool"
   - Name: `DevOpsDemo`
   - .NET CLR version: `No Managed Code`
   - Click OK

3. **Create a new Website**:
   - Right-click "Sites" → "Add Website"
   - Site name: `DevOpsDemo`
   - Application pool: `DevOpsDemo`
   - Physical path: `D:\inetpub\wwwroot\DevOpsDemo` (or your preferred location)
   - Binding: http, IP Address: All Unassigned, Port: 80 (or your preferred port)
   - Host name: (optional) enter your domain name
   - Click OK

4. **Copy Published Files**:
   - Copy all files and folders from `d:\test\publish\` to your IIS physical path (e.g., `D:\inetpub\wwwroot\DevOpsDemo\`)

5. **Verify web.config**:
   - The web.config from the publish folder configures IIS to properly route requests to the ASP.NET Core Module

### Step 3: Start the Website

1. In IIS Manager, select your website and click the green **Start** button on the right panel
2. Navigate to your website URL in a browser (e.g., http://localhost or http://yourserver)

You should see the DevOps Demo coming soon page with the countdown timer.

## Customizing the Page

To modify the content, edit `wwwroot/index.html`:
- Change the headline, tagline, and description
- Update feature items and icons
- Modify colors in the CSS section
- Update social media links
- Change the countdown date (currently March 21, 2026)

After editing, republish:
```powershell
dotnet publish -c Release -o publish
```

And copy the updated files to your IIS directory.

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "Module not found" error | Ensure ASP.NET Core Module is installed on the server |
| Port already in use | Change the port in IIS binding settings |
| 404 Not Found | Verify physical path points to the published folder, ensure web.config exists |
| Application won't start | Check Event Viewer for error details |
| Permission denied | Ensure IIS app pool has read/modify permissions on the physical path |

## Support

For ASP.NET Core hosting on IIS: https://docs.microsoft.com/en-us/aspnet/core/host-deploy/iis/