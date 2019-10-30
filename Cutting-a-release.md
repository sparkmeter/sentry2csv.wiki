```bash
# Install Twine
pip install twine

# Clear any lingering artifacts
rm -rf dist/

# Build the source and binary distributions
python3 setup.py sdist bdist_wheel

# Upload the built artifacts
python3 -m twine upload dist/*
```