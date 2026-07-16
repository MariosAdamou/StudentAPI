<<<<<<< HEAD
# StudentAPI
=======
# StudentAPI

A .NET 10 Web API project that manages student data.

## Overview

This repository contains the StudentAPI project created in Visual Studio. It targets .NET 10 and exposes endpoints to create, read, update and delete student records.

## Prerequisites

- .NET 10 SDK
- Visual Studio 2022/2026 or VS Code

## Build and run

From the repository root:

1. Restore and build:

   dotnet restore
   dotnet build

2. Run the project:

   dotnet run --project <path-to-project-csproj>

Replace <path-to-project-csproj> with the path to the .csproj file for the API project (for example, ./src/StudentAPI/StudentAPI.csproj).

## Notes

- The project targets .NET 10. Ensure you have the matching SDK installed.
- If you need help pushing the project to GitHub from this machine, run the commands below (they assume your remote repository is https://github.com/MariosAdamou/StudentAPI.git):

   cd "C:\Users\madamou\source\repos\FirstDotnet10Project\"
   git init
   git checkout -b main
   git remote add origin https://github.com/MariosAdamou/StudentAPI.git
   git add -A
   git commit -m "Initial commit"
   git push -u origin main

If push fails due to authentication, configure your Git credentials or use a personal access token.
>>>>>>> a8f1665 (Initial commit)
