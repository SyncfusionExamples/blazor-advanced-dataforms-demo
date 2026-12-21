# Advanced DataForm in Blazor

## Project Overview
This sample demonstrates how to create an advanced user form with the Syncfusion [Blazor Data Form](https://www.syncfusion.com/blazor-components/blazor-data-form) component. The application uses grouped form items to collect personal information, address details, and preferences, and applies validation, templates, and conditional field behavior to provide an interactive form experience.

## Features
- Uses the Syncfusion Blazor `SfDataForm` component to create an advanced user form.
- Organizes form fields into Personal Information, Address Details, and Preferences groups.
- Applies DataAnnotations validation through `DataAnnotationsValidator`.
- Displays validation feedback using tooltip validation mode.
- Uses custom templates with Syncfusion DatePicker, CheckBox, and DropDownList components.
- Demonstrates a custom `UniqueEmail` validation attribute.
- Enables conditional preference fields based on the newsletter selection.
- Validates the form when the submit button is clicked.

## Prerequisites
Ensure the following requirements are met before running this project:
- [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)
- [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/), or [Visual Studio Code](https://code.visualstudio.com/) with the C# Dev Kit extension

## Installation

### Clone the Repository
Clone the repository and navigate to the project directory:
```bash
git clone https://github.com/SyncfusionExamples/blazor-advanced-dataforms-demo.git
```
### Run the Application
**Visual Studio 2026**

1. Open the cloned repository folder.
2. Open the project file:

   `BlazorApp-net8.csproj`

3. Restore the NuGet packages by rebuilding the project.
4. Set the startup project to:

   `BlazorApp-net8`

5. Build the project.
6. Run the application using `Ctrl+F5`.
7. Open the application URL displayed by Visual Studio after launch.
8. Verify that the advanced user form is displayed.

**Visual Studio Code**

1. Open the cloned repository folder in Visual Studio Code.
2. Open the integrated terminal.
3. Navigate to the project directory:

```bash
cd blazor-advanced-dataforms-demo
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
7. Verify that the advanced user form is displayed.

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- Official documentation: [Blazor DataForm getting started documentation](https://blazor.syncfusion.com/documentation/data-form/getting-started)

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
