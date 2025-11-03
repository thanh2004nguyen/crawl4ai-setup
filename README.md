# Crawl4AI Installation and Setup Guide

This guide will walk you through installing and configuring Crawl4AI on your system.

## System Requirements

Before proceeding with the installation, please ensure your system meets the following requirements:

- **Python Version**: Python 3.8 or higher (Python 3.9+ recommended)
- **Operating System**: Windows, macOS, or Linux
- **RAM**: Minimum 4GB (8GB or more recommended for large-scale crawling)
- **Disk Space**: At least 500MB free space for dependencies
- **Internet Connection**: Required for downloading packages and crawling web content

### Checking Python Version

To check your Python version, run:

```bash
python --version
```

or

```bash
python3 --version
```

If Python is not installed or you need to upgrade, visit [python.org](https://www.python.org/downloads/) to download the latest version.

## Installation Steps

### Step 1: Create a Virtual Environment (Recommended)

**We strongly recommend using a virtual environment** to avoid conflicts with other Python libraries on your system. However, if you prefer, you can skip this step and install directly to your system.

**Option A: Using Virtual Environment (Recommended)**

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

You should see `(venv)` in your command prompt, indicating the virtual environment is active.

**Option B: Install Directly to System**

If you prefer to install directly to your system without a virtual environment, you can skip Step 1 and proceed to Step 2. Note that this may cause conflicts with other Python packages in the future.

### Step 2: Install Crawl4AI

Install Crawl4AI and its dependencies using pip:

```bash
pip install -r requirements.txt
```

Alternatively, you can install directly:

```bash
pip install crawl4ai playwright
```

### Step 3: Install Playwright Browsers

Crawl4AI uses Playwright for JavaScript rendering. Install the required browsers:

```bash
playwright install chromium
```

If you need additional browsers:

```bash
playwright install chromium firefox webkit
```

### Step 4: Verify Installation

Run the following commands to verify that everything is installed correctly:

```bash
python -c "import crawl4ai; print('✓ Crawl4AI installed successfully')"
python -c "import playwright; print('✓ Playwright installed successfully')"
```

Or use Crawl4AI's built-in verification:

```bash
crawl4ai-doctor
```

This command checks:
- Python version compatibility
- Playwright installation status
- Environment configuration
- Potential conflicts

## Basic Usage Example

Create a test file `test_crawl.py` to verify everything works:

```python
import asyncio
from crawl4ai import AsyncWebCrawler

async def main():
    async with AsyncWebCrawler() as crawler:
        result = await crawler.arun(url="https://example.com")
        print("Status:", result.status_code)
        print("Markdown preview:")
        print(result.markdown[:500])

if __name__ == "__main__":
    asyncio.run(main())
```

Run the test:

```bash
python test_crawl.py
```

If successful, you should see the crawled content from example.com.

## Optional Features

Crawl4AI supports additional features that can be installed if needed:

**For AI/ML features (Torch):**
```bash
pip install crawl4ai[torch]
crawl4ai-setup
```

**For Transformers integration:**
```bash
pip install crawl4ai[transformer]
crawl4ai-setup
```

**For all optional features:**
```bash
pip install crawl4ai[all]
crawl4ai-setup
crawl4ai-download-models
```

## Troubleshooting

### Common Issues

**Issue: "Python version not supported"**
- Solution: Ensure you have Python 3.8 or higher installed

**Issue: "playwright not found"**
- Solution: Run `playwright install chromium` after installing the package

**Issue: "Import errors"**
- Solution: Make sure your virtual environment is activated and all packages are installed

**Issue: "Browser download fails"**
- Solution: Check your internet connection and firewall settings. You may need to run `playwright install` with administrator/sudo privileges.

### Getting Help

- **Official Documentation**: [docs.crawl4ai.com](https://docs.crawl4ai.com/)
- **GitHub Repository**: [github.com/unclecode/crawl4ai](https://github.com/unclecode/crawl4ai)
- **Run diagnostics**: Use `crawl4ai-doctor` to identify configuration issues

## Next Steps

After successful installation, you can:

1. Explore the [Crawl4AI documentation](https://docs.crawl4ai.com/) for detailed usage examples
2. Check out example scripts in the official repository
3. Configure advanced settings like proxies, custom headers, or extraction rules

Happy crawling! 🕷️🤖

