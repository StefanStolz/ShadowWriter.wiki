# Project Info Generator

## Overview
The Project Info Generator is a feature of ShadowWriter that automatically embeds project-specific information from your `.csproj` file directly into your source code. This feature provides convenient, compile-time access to important project metadata.

## Usage
The Project Info Generator automatically creates a static class called `TheProject` in your project's namespace. No additional configuration or attributes are required - it works out of the box when you install ShadowWriter.

## Available Properties
The generated `TheProject` class provides the following static properties:

| Property | Description | Example |
|----------|-------------|---------|
| `FullPath` | The complete path to the project file | `/path/to/YourProject.csproj` |
| `ProjectDirectory` | The directory containing the project file | `/path/to/` |
| `Name` | The name of the project | `YourProject` |
| `OutDir` | The output directory for compiled artifacts | `/path/to/artifacts/bin/YourProject/debug/` |
| `Version` | The current version of the project | `1.0.0` |
| `RootNamespace` | The root namespace of the project | `YourProject` |

## Example Usage

```csharp
// Access project information anywhere in your code 
Console.WriteLine($"Project Name: {TheProject.Name}"); 
Console.WriteLine($"Project Version: {TheProject.Version}"); 
Console.WriteLine($"Project Output Directory: {TheProject.OutDir}");
```


## Common Use Cases
- Accessing project version information at runtime
- Logging and diagnostics that require project metadata
- Build-time configuration and environment setup
- Resource path resolution relative to project directory

## Benefits
- **Compile-time Safety**: Access project information with full type safety
- **Zero Configuration**: Works automatically with no additional setup
- **Always Up-to-date**: Values are updated automatically during compilation
- **No Runtime Dependencies**: All information is embedded at compile time

## Technical Details
- Values are extracted from the MSBuild project file during compilation
- The generated class is marked with `[CompilerGenerated]` attribute
- The implementation is thread-safe as all properties are static and immutable

## Notes
- The generated class is internal by default
- Values reflect the state of the project at compile time
- Changes to the project file require recompilation to be reflected in the generated code

## Best Practices
- Use these properties instead of hardcoding project information
- Consider using this feature for build-time configuration
- Leverage the project directory information for relative path calculations