# CYZSH - Facebook Auto Share Tool

## Overview
This is a Python console application designed for Facebook token generation and automated sharing functionality. The tool provides a comprehensive interface for managing Facebook authentication tokens and performing automated sharing operations.

## Recent Changes
- **2025-09-22**: Initial setup in Replit environment
  - Configured Python 3.12 environment
  - Installed dependencies using uv package manager
  - Set up console workflow for interactive terminal usage
  - Application successfully running with all features accessible

## Project Architecture
- **Main Application**: `cyzsh.py` - Console-based interactive application
- **Package Management**: Uses `uv` with `pyproject.toml` configuration
- **Dependencies**: 
  - `aiohttp>=3.12.15` - Async HTTP client
  - `requests>=2.32.5` - HTTP library for API calls
  - `rich>=14.1.0` - Terminal formatting and UI components
- **Data Storage**: Local JSON file (`resources.json`) for storing tokens and cookies
- **Architecture Pattern**: Async/await pattern for web requests, object-oriented design

## User Preferences
- Console-based application with rich terminal interface
- Interactive menu system for navigation
- Supports multiple Facebook token types (EAAAAU, EAAD6V7, EAAG)
- Resource management system for storing and testing tokens

## Current Status
- **Running Environment**: Replit with Python 3.12
- **Application Status**: Fully functional console application
- **Workflow**: Configured as "Console App" with console output
- **Dependencies**: All installed and working correctly

## Key Features
1. **Token Generator**: Generates various Facebook API tokens
2. **Resource Management**: Store and manage authentication tokens/cookies
3. **Spam Share**: Automated Facebook sharing functionality
4. **Interactive UI**: Rich console interface with menus and progress bars

## Technical Notes
- Application runs on the main thread and requires user interaction
- Uses asyncio for handling async operations
- Implements proper error handling and user feedback
- Local database using JSON file storage
- No web interface - purely console-based application