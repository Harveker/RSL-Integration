# Security Policy

## Supported Versions

This project is currently in active development. Security updates will be applied to the latest version.

| Version | Supported          |
| ------- | ------------------ |
| latest  | :white_check_mark: |

## Reporting a Vulnerability

If you discover a security vulnerability in this project, please report it by:

1. **DO NOT** open a public issue
2. Send a private security advisory through GitHub's security tab
3. Or contact the maintainers directly through GitHub private messages

Please include:
- Description of the vulnerability
- Steps to reproduce
- Potential impact
- Suggested fix (if any)

We will respond to security reports within 48 hours and work to address the issue promptly.

## Security Best Practices for Contributors

### 1. **Never Commit Sensitive Information**
- API keys, tokens, or credentials
- Personal information (full names, addresses, phone numbers, emails)
- Private WiFi credentials or network configurations
- Hardware serial numbers or device IDs

### 2. **Use Environment Variables**
- For any configuration that might contain sensitive data, use environment variables
- Create a `.env.example` file with placeholder values
- Add `.env` to `.gitignore` (already configured)

### 3. **Code Review**
- All code changes should be reviewed for security implications
- Check for hardcoded secrets or personal information
- Validate input from sensors and external sources

### 4. **Dependencies**
- Keep PlatformIO and Arduino libraries up to date
- Review library code when adding new dependencies
- Use trusted sources for libraries

### 5. **Git Hygiene**
- Use the `.mailmap` file to maintain privacy in git history
- Configure git to use your GitHub no-reply email:
  ```bash
  git config user.email "username@users.noreply.github.com"
  git config user.name "YourGitHubUsername"
  ```

## Privacy Protection

This repository uses a `.mailmap` file to anonymize contributor identities in the git log. This helps protect personal information while maintaining contribution history.

## Secure Coding Guidelines for Arduino/Embedded Systems

1. **Input Validation**: Always validate sensor readings before using them in control logic
2. **Bounds Checking**: Ensure array indices are within valid ranges
3. **Safe Defaults**: Initialize all variables and use safe default states (e.g., motors off)
4. **Fail-Safe Design**: Implement emergency stop mechanisms
5. **Code Documentation**: Document security-relevant design decisions

## Acknowledgments

We appreciate responsible disclosure and will acknowledge security researchers who help improve the project's security.
