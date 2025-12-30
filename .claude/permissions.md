# Project Permissions

This project has autonomous execution permissions for Claude Code.

## Authorized Actions

Claude Code is authorized to execute autonomously:

- **Bash commands**: All shell commands for development, build, deployment
- **Python commands**: pip, virtual environments, script execution, testing
- **Maven commands**: build, test, package, dependency management
- **Angular/Node commands**: npm/yarn, ng serve, ng build, ng test
- **File operations**: Create, modify, delete files and directories
- **Documentation**: Generate and update all project documentation

## Notes

- These permissions were granted to enable full autonomous development workflow
- Claude Code can make technical decisions and execute commands without explicit approval for each action
- Focus on following best practices and maintaining code quality
