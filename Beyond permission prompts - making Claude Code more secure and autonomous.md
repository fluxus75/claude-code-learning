# Beyond permission prompts: making Claude Code more secure and autonomous

**Category:** Coding  
**Product:** Claude Code  
**Date:** October 8, 2025  
**Reading time:** 5 min

---

## Overview

In Claude Code, Claude writes, tests, and debugs code alongside you, navigating your codebase, editing multiple files, and running commands to verify its work. Giving Claude this much access to your codebase and files can introduce risks, especially in the case of prompt injection, such as Claude deleting files you didn't intend.

To help address this, we've introduced two new features in Claude Code built on top of sandboxing, both currently available.

---

## Our current approach to keeping users secure

Claude Code runs on a permission-based model: by default, it's read-only, which means it asks for permission before making changes to your files. This ensures user control and transparency.

But constantly clicking "approve" slows down development and can lead to 'approval fatigue', where users might approve changes without careful review just to keep moving forward.

---

## Sandboxing: a safer and more autonomous approach

Sandboxing creates pre-defined boundaries within which Claude can work more freely, instead of asking for permission on every action.

With our update to Claude Code, we're shifting to this approach. We're building both:

**Filesystem isolation:** ensures that Claude can only access or modify specific directories. This is particularly important for preventing unintended modifications to system files or other sensitive directories.

**Network isolation:** ensures that Claude can only connect to approved servers. This prevents a prompt-injected Claude from exfiltrating data to unexpected servers.

It is worth noting that effective sandboxing requires both filesystem and network isolation. Without network isolation, Claude could still exfiltrate data even if restricted to a specific directory.

---

## Two new sandboxing features in Claude Code

### Sandboxed bash tool: safe bash execution without permission prompts

Today, we're introducing a new sandbox runtime, available in research preview, that lets you define which directories Claude can access and modify, and which network connections are allowed—all outside of any single request.

We've built this on top of OS level primitives such as Linux bubblewrap, which provides:

**Filesystem isolation,** by allowing read and write access to the current working directory, but blocking the modification of files or directories outside of it. The working directory can be configured, allowing you to restrict Claude to a specific project or subdirectory within your codebase.

**Network isolation,** by only allowing internet access through a unix domain socket connected to a proxy server running outside the sandbox. This proxy can be configured to allow or deny specific URLs, hosts, and IP addresses.

Both components are configurable: you can easily choose to allow or disallow specific file paths or network endpoints.

Sandboxing ensures that even a successful prompt injection is fully isolated, and cannot impact other parts of your system or exfiltrate sensitive data.

**To get started with this feature, run:**
```bash
claude --sandbox
```

Read more technical details about our security model here.

To make it easier for other teams to build safer agents, we have open sourced our sandboxing code. We believe that security and autonomy aren't mutually exclusive, and that others can benefit from the infrastructure we've built.

---

## Claude Code on the web: running Claude Code securely in the cloud

Today, we're also releasing Claude Code on the web, enabling users to run Claude Code securely in the cloud without needing local infrastructure or managing sandboxes.

Claude Code on the web uses a custom proxy service that transparently handles all git interactions. The proxy validates all git operations and prevents unauthorized access to private repositories, ensuring that Claude cannot clone or access repositories you haven't explicitly approved.

---

## Getting started

Our new sandboxed bash tool and Claude Code on the web offer substantial improvements in both security and autonomy.

To get started with these tools:

- Run `claude --sandbox` and check out our docs on how to configure this sandbox.
- Go to claude.com/code to try out Claude Code on the web.

Or, if you're building your own agents, check out our open-sourced sandboxing code, and consider integrating it into your systems.

---

## FAQ

**What happens if Claude Code encounters a permission it needs but doesn't have?**

In sandboxed mode, Claude Code cannot access restricted directories or networks—it simply cannot perform those operations. This is preferable to permission fatigue because it establishes clear boundaries upfront rather than constantly requesting approval.

**Can I configure which directories are accessible in sandboxed mode?**

Yes. The sandboxing system is fully configurable. You can specify which directories Claude can read/write to and which network endpoints are allowed. This gives you fine-grained control over the boundaries Claude operates within.

**Is Claude Code on the web as secure as locally sandboxed execution?**

Claude Code on the web provides strong security guarantees through its proxy-based architecture. The proxy validates all operations and prevents unauthorized access. For maximum control, local sandboxing gives you direct OS-level isolation boundaries.

**What if I need to allow Claude to access a specific external service?**

You can configure the network proxy to allow specific URLs, hosts, or IP addresses. This gives you precise control over which external services Claude can connect to while maintaining overall network isolation.