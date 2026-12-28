# SLPM Package Structure

---

#### A `.slpm` package (custom extension) will be a `tar.gz` archive consisting of two parts:
+ 1. **Payload**: The actual software files (binaries, configs, etc.)
+ 2. **Metadata**: A `metadata.json` file describing the package. (Seen in example_metadata.json)

#### Why this structure was chosen:
+ 1. Simplicity & Compatibility: `tar.gz` is widely supported and easy to work with in Python
+ 2. Metadata in JSON: It is both human-readable and machine-parsable
+ 3. Explicit File List: Ensure we can track and remove files during uninstallation

