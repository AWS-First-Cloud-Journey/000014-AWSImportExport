# AWS VM Import/Export Workshop

A comprehensive hands-on workshop for learning AWS VM Import/Export functionality, enabling migration of virtual machines between on-premises environments and AWS cloud infrastructure.

## Overview

This workshop provides practical experience with AWS VM Import/Export services, covering the complete process of migrating virtual machines to and from AWS. Participants will learn to deploy VMs, configure import/export processes, and manage hybrid cloud scenarios.

## Workshop Structure

The workshop is organized into 5 main sections:

1. **VM Deployment** - Setting up virtual machines for migration scenarios
2. **Import Process** - Importing on-premises VMs to AWS EC2 instances
3. **Export Process** - Exporting AWS EC2 instances to downloadable VM formats
4. **Video Content** - Supplementary multimedia learning materials
5. **Cleanup** - Proper resource cleanup and cost management

## Prerequisites

- Basic understanding of virtualization concepts
- AWS account with appropriate permissions
- Familiarity with EC2 and VPC services
- Hugo static site generator (v0.92.2+ recommended)

## Getting Started

### Local Development

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd 000014-AWSImportExport
   ```

2. **Initialize theme submodule:**
   ```bash
   git submodule update --init --recursive
   ```

3. **Start Hugo development server:**
   ```bash
   hugo server -D
   ```

4. **Access the workshop:**
   Open your browser to `http://localhost:1313`

### Building for Production

```bash
hugo --minify
```

The generated site will be available in the `public/` directory.

## Technical Details

- **Framework:** Hugo Static Site Generator
- **Theme:** hugo-theme-learn (workshop variant)
- **Languages:** English and Vietnamese support
- **Deployment:** Static hosting compatible (S3, CloudFront, etc.)

## Workshop Content

This workshop covers:

- VM Import/Export service fundamentals
- Supported VM formats and requirements
- Network and security considerations
- Cost optimization strategies
- Troubleshooting common migration issues
- Best practices for hybrid cloud scenarios

## Language Support

The workshop content is available in multiple languages:
- English (default)
- Vietnamese (Tiếng Việt)

Language selection is available through the site navigation.

## Part of AWS First Cloud Journey

This workshop is part of the comprehensive AWS First Cloud Journey educational program, designed to provide hands-on experience with essential AWS services and migration scenarios.

## Contributing

This workshop is part of a larger educational initiative. For contributions or issues, please follow the repository's contribution guidelines.

## License

Educational content provided for learning purposes. Please refer to the repository license for usage terms.

---

**Note:** This workshop involves creating and managing AWS resources that may incur costs. Always follow the cleanup procedures to avoid unexpected charges.
