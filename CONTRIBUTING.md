# Contributing to Enterprise Helm Chart

Thank you for your interest in contributing to the Enterprise Helm Chart for Mainframe Modernization!

## How to Contribute

### Reporting Bugs

1. Check if the bug has already been reported in the Issues section
2. If not, create a new issue with:
   - Clear description of the problem
   - Steps to reproduce
   - Expected behavior
   - Actual behavior
   - Your Helm and Kubernetes versions

### Suggesting Features

1. Open an issue describing the feature
2. Explain the use case and benefit
3. Discuss the implementation approach

### Pull Requests

1. Fork the repository
2. Create a feature branch from `main`
3. Make your changes
4. Test your changes:
   ```bash
   # Lint the chart
   helm lint .

   # Template validation for each environment
   helm template test . -f values-dev.yaml --debug
   helm template test . -f values-staging.yaml --debug
   helm template test . -f values-production.yaml --debug
   ```
5. Commit with a clear message
6. Push and create a Pull Request

## Development Guidelines

### Helm Chart Best Practices

- Use `_helpers.tpl` for reusable template functions
- Document all values in `values.yaml`
- Include comments for complex configurations
- Test across multiple Kubernetes versions

### Code Style

- Use 2 spaces for YAML indentation
- Keep lines under 120 characters
- Use meaningful variable names
- Add comments for non-obvious logic

### Testing

- Test chart installation with different configurations
- Verify all deployment strategies work
- Check Istio integration when enabled
- Validate network policies

## Questions?

Feel free to open an issue for any questions or discussions!

