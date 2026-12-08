# How to Create and Customize Ports in the Blazor Diagram Component

## Project Overview
This sample demonstrates how to create, add, and customize ports on nodes in the Syncfusion [Blazor Diagram](https://www.syncfusion.com/blazor-components/blazor-diagram) component. Ports are added to a node programmatically at runtime, their properties are updated dynamically, and a custom-shaped port is defined when the node is created.

## Features
- Uses the Syncfusion Blazor `SfDiagramComponent` to display two nodes.
- Defines a custom star-shaped port on the first node by using the `Shape`, `PathData`, `Style`, and `Constraints` properties of `PointPort`.
- Adds four ports to the first node (left, right, top, and bottom) when the **Add** button is clicked.
- Updates the offset of the first port at runtime with `BeginUpdate` and `EndUpdate` when the **Upadte** button is clicked.
- Uses the `PortConstraints.Draw` constraint so that connectors can be drawn from the port.

## Prerequisites
Ensure the following requirements are met before running this project:
- Visual Studio 2022 or Visual Studio Code
- [.NET 10.0 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later

## Installation

### Clone the Repository
Clone the repository and navigate to the project directory:
```bash
git clone https://github.com/SyncfusionExamples/how-to-create-and-customize-ports-in-the-blazor-diagram-component.git
cd how-to-create-and-customize-ports-in-the-blazor-diagram-component
```

### Run the Application
**Visual Studio 2022**

1. Open the cloned repository folder.
2. Open the project file:

   `BlazorApp_Group.csproj`

3. Restore the NuGet packages by rebuilding the project.
4. Set the startup project to:

   `BlazorApp_Group`

5. Build the project.
6. Run the application using `Ctrl+F5`.
7. Open the application URL displayed by Visual Studio after launch.
8. Click **Add** to add the ports and **Upadte** to update the first port, and verify the result in the Blazor Diagram.

**Visual Studio Code**

1. Open the cloned repository folder in Visual Studio Code.
2. Open the integrated terminal.
3. Navigate to the project directory:

```bash
cd how-to-create-and-customize-ports-in-the-blazor-diagram-component
```

4. Restore the NuGet packages:

```bash
dotnet restore
```

5. Run the project:

```bash
dotnet run
```

6. Open the local URL displayed in the terminal after the application starts.
7. Click **Add** to add the ports and **Upadte** to update the first port, and verify the result in the Blazor Diagram.

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- Official documentation: [Blazor Diagram ports documentation](https://blazor.syncfusion.com/documentation/diagram/ports/ports)
- Online example: [Blazor Diagram ports demo](https://blazor.syncfusion.com/demos/diagramcomponent/ports?theme=fluent)

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
