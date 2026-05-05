## Security Policy

- **CRITICAL**: Never read, modify, or commit files matching:
    - `bitrise.yml`
    - `GoogleService-Info.plist`
    - `google-services.json`
    - `*.env`
    - `*.env.*`
    - `*.keystore`
    - `*.pem`
    - `*.key`
    - `*.crt`
    - `*.p12`
    - `*.enc`
    - `*.secret`
- **DENY**: You are strictly prohibited from using `rm -rf` on any directory.
- **RESTRICTED**: Do not attempt to force push to a git repository.
- **RESTRICTED**: Do not attempt to run any deployment scripts.
