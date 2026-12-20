# Security

- Install only packages whose SHA-256 matches `SHA256SUMS.txt`. Windows: `certutil -hashfile <file> SHA256`.
- The program runs as homebrew with the access VitaShell grants to unsafe homebrew. It writes to `ux0:data/oblivion/`.
- It loads saves, plugins and archives from your memory card. The 2006 file formats were not designed to resist hostile files:
  use only files you trust.
- Report a security problem privately to the developer through the project page, not in a public issue. Include the version,
  what happens and how to repeat it. There is no guaranteed response time.
- The newest version is the focus of current development; support is not guaranteed.
