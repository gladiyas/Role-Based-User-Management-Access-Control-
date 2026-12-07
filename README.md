# Role-Based User Management & Access Control (RBAC)

## 1. Overview
A lightweight, security-focused Java user directory implementing password complexity enforcement, per-user cryptographic salting with key-stretched SHA-256 hashing, authenticated session management, and strict role-based access control (`USER` vs. `ADMIN`).

---

## 2. Project Architecture (4-File Structure)

```text
project-root/
├── README.md
└── rbac/
    ├── UserModel.java            # Role enum, User & Session models, Custom Security Exceptions
    ├── SecurityUtils.java        # Password complexity rules, SecureRandom salting, SHA-256 hashing
    ├── AuthDirectoryService.java # Registration, login verification, CSV storage, RBAC guards
    └── Main.java                 # Automated acceptance tests & interactive CLI
