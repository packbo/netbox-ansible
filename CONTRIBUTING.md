# Contributing to NetBox Ansible Integration

We welcome contributions to the NetBox Ansible Integration project! This document provides guidelines for contributors.

## Getting Started

### Prerequisites

- Git installed and configured
- Python 3.8+ and Ansible 2.9+
- Basic understanding of NetBox and Ansible
- GitHub account

### Development Setup

1. **Fork the repository**
   ```bash
   # Fork on GitHub, then clone your fork
   git clone https://github.com/YOUR_USERNAME/netbox-ansible.git
   cd netbox-ansible
   ```

2. **Add upstream remote**
   ```bash
   git remote add upstream https://github.com/pbonny/netbox-ansible.git
   ```

3. **Create virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

4. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   pip install -r requirements-dev.txt
   ```

## Contribution Types

### Bug Reports

When reporting bugs, please include:

1. **Environment information**
   - Ansible version
   - NetBox version
   - Python version
   - Operating system

2. **Detailed description**
   - Steps to reproduce
   - Expected behavior
   - Actual behavior
   - Error messages (full output)

3. **Minimal example**
   - Simplified playbook or configuration
   - Inventory setup
   - Any relevant variables

### Feature Requests

1. **Use case description**
   - What problem does this solve?
   - Who would benefit from this feature?

2. **Implementation ideas**
   - Suggested approach
   - Potential challenges
   - Alternative solutions

3. **Acceptance criteria**
   - What defines "done"?
   - How should it be tested?

### Code Contributions

#### Development Workflow

1. **Create feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes**
   - Follow existing code style
   - Add tests for new functionality
   - Update documentation

3. **Test your changes**
   ```bash
   # Run tests
   pytest
   
   # Lint code
   flake8 roles/ playbooks/
   black roles/ playbooks/
   
   # Test playbooks
   ansible-playbook --check playbooks/your-playbook.yml
   ```

4. **Commit your changes**
   ```bash
   git add .
   git commit -m "feat: add your feature description"
   ```

5. **Push and create PR**
   ```bash
   git push origin feature/your-feature-name
   # Create Pull Request on GitHub
   ```

#### Code Style Guidelines

**Python Code:**
- Follow PEP 8
- Use type hints where appropriate
- Maximum line length: 120 characters
- Use descriptive variable names

**YAML Code:**
- Use 2 spaces for indentation
- Quote strings when necessary
- Use consistent ordering for keys
- Add comments for complex logic

**Ansible Best Practices:**
- Make tasks idempotent
- Use proper error handling
- Include meaningful task names
- Group related tasks

#### Testing Guidelines

**Unit Tests:**
- Test individual functions and modules
- Mock external dependencies
- Cover edge cases and error conditions
- Aim for >80% code coverage

**Integration Tests:**
- Test complete workflows
- Use test NetBox instance
- Verify NetBox API interactions
- Test with different scenarios

**Documentation Tests:**
- Verify examples work correctly
- Check links and references
- Ensure consistency across languages

## Documentation Contributions

### Types of Documentation

1. **Code Documentation**
   - Inline comments
   - Docstrings for functions
   - Module documentation

2. **User Documentation**
   - README files
   - Usage examples
   - Troubleshooting guides

3. **Developer Documentation**
   - Architecture overview
   - Development setup
   - Contributing guidelines

### Documentation Style

- Use clear, concise language
- Include practical examples
- Provide step-by-step instructions
- Add screenshots where helpful
- Keep translations in sync

## Review Process

### Pull Request Review

All contributions go through code review:

1. **Automated checks**
   - Code style validation
   - Test suite execution
   - Security scanning

2. **Peer review**
   - Code quality assessment
   - Functionality verification
   - Documentation review

3. **Maintainer approval**
   - Final approval
   - Merge coordination
   - Release planning

### Review Criteria

- **Functionality**: Does it work as intended?
- **Quality**: Is the code well-written and maintainable?
- **Testing**: Are tests comprehensive and passing?
- **Documentation**: Is documentation clear and complete?
- **Performance**: Does it meet performance requirements?

## Community Guidelines

### Code of Conduct

- Be respectful and inclusive
- Welcome newcomers and help them learn
- Focus on constructive feedback
- Assume good intentions

### Communication Channels

- **GitHub Issues**: Bug reports and feature requests
- **GitHub Discussions**: General questions and ideas
- **Pull Requests**: Code contributions and reviews

### Recognition

Contributors are recognized through:
- Contributor list in README
- Release notes attribution
- Community highlights
- Conference speaking opportunities

## Release Process

### Version Management

- Follow Semantic Versioning (SemVer)
- Use Git tags for releases
- Maintain CHANGELOG
- Document breaking changes

### Release Checklist

1. **Code quality**
   - All tests passing
   - Documentation updated
   - Security review completed

2. **Release preparation**
   - Update version numbers
   - Generate CHANGELOG
   - Create release notes

3. **Release execution**
   - Create Git tag
   - Build and publish
   - Update documentation

## Getting Help

If you need help contributing:

1. **Check existing documentation**
   - README files
   - Development guide
   - Troubleshooting guide

2. **Search existing issues**
   - Look for similar problems
   - Check if already addressed

3. **Ask the community**
   - GitHub Discussions
   - Create an issue
   - Contact maintainers

---

Thank you for contributing to NetBox Ansible Integration! Your contributions help make this project better for everyone.