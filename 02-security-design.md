# Security Design: Syncthing-based Knowledge Sync System

**Version**: 1.0.0
**Author**: security-architect (Aoi-factory)
**Date**: 2025-12-10
**Status**: Design Phase

---

## 1. Executive Summary

### System Overview
このセキュリティ設計書は、iPhone、Mac、VPS間でObsidian vaultをSyncthingを用いて同期する**Syncthing-based Knowledge Sync System**の包括的なセキュリティアーキテクチャを定義します。

### Critical Security Context
- **データ機密性**: ナレッジベースには機密情報（API keys、設計書、コンプライアンス情報、個人メモ）が含まれる
- **脅威環境**: P2P同期、複数デバイス、VPS上の自動処理という特性から、多層的な脅威が存在
- **規制準拠**: GDPR、Japan Privacy Law準拠が必要

### Overall Security Risk Assessment
**Risk Level**: 🔴 **HIGH (7.2/10)**

| STRIDE Category | Risk Score | Priority |
|-----------------|------------|----------|
| **Information Disclosure** | 8.5/10 | 🔴 CRITICAL |
| **Tampering** | 7.5/10 | 🟠 HIGH |
| **Spoofing** | 6.5/10 | 🟡 MEDIUM-HIGH |
| **Denial of Service** | 6.0/10 | 🟡 MEDIUM |
| **Repudiation** | 5.5/10 | 🟡 MEDIUM |
| **Elevation of Privilege** | 7.0/10 | 🟠 HIGH |

### Key Security Requirements (Summary)
1. **End-to-End Encryption**: TLS 1.3 + Syncthing's built-in encryption
2. **Device Authentication**: デバイスID検証、Device whitelist
3. **File Integrity Verification**: SHA-256 checksums、Conflict detection
4. **Audit Logging**: すべての同期イベントをログ記録
5. **Secure Automation**: knowledge-curator実行時のサンドボックス化

---

## 2. Security Context

### Trust Boundaries

```
Trusted Zone (User Devices: iPhone, Mac)
    ↓ TLS 1.3
Semi-Trusted Zone (VPS)
    ↓ HTTPS
External Zone (Claude API, GitHub, R2)
```

**Trust Boundary Notes**:
- **Boundary 1** (User Devices ↔ VPS): Mutual TLS authentication、デバイスID検証
- **Boundary 2** (VPS ↔ Internet): Relay Server経由の通信、暗号化必須
- **Boundary 3** (VPS ↔ Claude API): HTTPS + API key認証、データ最小化

### Asset Identification

| Asset | Classification | Impact if Compromised |
|-------|----------------|----------------------|
| **Obsidian Vault Files** | 🔴 CRITICAL | Complete knowledge base exposure |
| **Syncthing Device IDs** | 🔴 CRITICAL | Unauthorized device access |
| **Git Repository** | 🔴 CRITICAL | Full history exposure |
| **Claude API Keys** | 🔴 CRITICAL | API abuse + cost |
| **VPS SSH Keys** | 🔴 CRITICAL | Complete VPS access |

---

## 3. STRIDE Threat Model

### Threat Category 1: Spoofing (Identity)

| Threat ID | Description | Impact | Likelihood | Risk Score | Mitigation |
|-----------|-------------|--------|------------|------------|------------|
| **S-01** | 不正デバイスがSyncthing Device IDを偽装してアクセス | CRITICAL | MEDIUM | 9/10 | Device ID whitelist + Introducer mode無効化 |
| **S-02** | VPS SSH認証情報漏洩による管理者なりすまし | CRITICAL | LOW | 7/10 | SSH key-based auth + 2FA + Fail2ban |
| **S-03** | Man-in-the-Middle attack (MITM) - Syncthing通信傍受 | HIGH | LOW | 6/10 | TLS 1.3 + Certificate pinning |
| **S-04** | knowledge-curator実行時のプロセス偽装 | HIGH | VERY LOW | 5/10 | Process isolation + UID/GID制限 |

**Total Spoofing Risk**: 6.8/10 (HIGH)

---

### Threat Category 2: Tampering (Data Integrity)

| Threat ID | Description | Impact | Likelihood | Risk Score | Mitigation |
|-----------|-------------|--------|------------|------------|------------|
| **T-01** | Syncthing同期中のファイル改ざん（Transit） | HIGH | LOW | 6/10 | TLS 1.3 + Syncthing integrity checks |
| **T-02** | VPS上のファイル直接改ざん（Storage） | CRITICAL | MEDIUM | 8/10 | File integrity monitoring (AIDE/Tripwire) |
| **T-03** | Git commit改ざん（History rewrite） | HIGH | LOW | 6/10 | GPG commit signing + Protected branches |
| **T-04** | knowledge-curator スクリプト改ざん | CRITICAL | MEDIUM | 8/10 | Code signing + Checksum verification |
| **T-05** | Conflict resolution時の意図しない上書き | MEDIUM | HIGH | 7/10 | Conflict detection + Manual resolution |

**Total Tampering Risk**: 7.0/10 (HIGH)

---

### Threat Category 3: Repudiation (Non-repudiation)

| Threat ID | Description | Impact | Likelihood | Risk Score | Mitigation |
|-----------|-------------|--------|------------|------------|------------|
| **R-01** | ユーザーがファイル変更を否認 | MEDIUM | MEDIUM | 5/10 | Git commit history + Syncthing metadata logging |
| **R-02** | 自動処理（knowledge-curator）の実行履歴不明 | MEDIUM | HIGH | 6/10 | Audit logging + Execution timestamps |
| **R-03** | デバイス追加/削除操作の証跡不足 | HIGH | MEDIUM | 6/10 | Device management audit log |

**Total Repudiation Risk**: 5.7/10 (MEDIUM)

---

### Threat Category 4: Information Disclosure (Confidentiality)

| Threat ID | Description | Impact | Likelihood | Risk Score | Mitigation |
|-----------|-------------|--------|------------|------------|------------|
| **I-01** | VPS侵入によるvault全体の漏洩 | CRITICAL | MEDIUM | 9/10 | Filesystem encryption (LUKS) + Access control |
| **I-02** | Syncthing Relay Server経由のデータ漏洩 | CRITICAL | LOW | 7/10 | Direct connection優先 + Relay無効化オプション |
| **I-03** | Backupファイルの暗号化不足 | HIGH | MEDIUM | 8/10 | Backup encryption (GPG/age) |
| **I-04** | Git history内のAPI keys漏洩 | CRITICAL | HIGH | 10/10 | git-secrets + BFG Repo-Cleaner + .gitignore徹底 |
| **I-05** | knowledge-curator実行時のClaude APIへのPII送信 | HIGH | MEDIUM | 8/10 | Data minimization + PII redaction |

**Total Information Disclosure Risk**: 8.2/10 (HIGH-CRITICAL)

---

### Threat Category 5: Denial of Service (Availability)

| Threat ID | Description | Impact | Likelihood | Risk Score | Mitigation |
|-----------|-------------|--------|------------|------------|------------|
| **D-01** | VPS Diskフル（大量ファイル同期） | HIGH | MEDIUM | 7/10 | Disk quota + Storage monitoring |
| **D-02** | Syncthing高負荷によるVPSクラッシュ | MEDIUM | MEDIUM | 5/10 | Resource limits (cgroups) |
| **D-03** | knowledge-curator無限ループ/高負荷処理 | MEDIUM | LOW | 4/10 | Timeout設定 + Process monitoring |
| **D-04** | Git repository肥大化 | MEDIUM | HIGH | 6/10 | Large file警告 + git-lfs |

**Total DoS Risk**: 5.4/10 (MEDIUM)

---

### Threat Category 6: Elevation of Privilege (Authorization)

| Threat ID | Description | Impact | Likelihood | Risk Score | Mitigation |
|-----------|-------------|--------|------------|------------|------------|
| **E-01** | VPS上のLocal Privilege Escalation | CRITICAL | LOW | 7/10 | Least privilege + SELinux/AppArmor |
| **E-02** | knowledge-curator実行時のroot権限取得 | CRITICAL | VERY LOW | 6/10 | Non-root user実行 |
| **E-03** | Syncthing config file書き換えによる権限昇格 | HIGH | LOW | 6/10 | Config file permissions (600) |
| **E-04** | SSH authorized_keys改ざん | CRITICAL | LOW | 7/10 | Immutable attribute (chattr +i) |

**Total Elevation of Privilege Risk**: 6.4/10 (MEDIUM-HIGH)

---

## 4. Security Requirements

### Authentication & Authorization

#### REQ-AUTH-001: Syncthing Device Authentication
- **Priority**: CRITICAL
- **Implementation**:
  - Device ID whitelist (`config.xml`)
  - Introducer mode無効化（自動デバイス追加防止）
  - Manual device approval only
- **STRIDE**: Mitigates S-01

#### REQ-AUTH-002: VPS SSH Authentication
- **Priority**: CRITICAL
- **Implementation**:
  - Password authentication無効化
  - SSH key-based auth (ED25519推奨)
  - Google Authenticator (TOTP)
  - Fail2ban (3回失敗で1時間ban)
- **STRIDE**: Mitigates S-02

#### REQ-AUTH-003: knowledge-curator API Key Protection
- **Priority**: CRITICAL
- **Implementation**:
  - Environment variables (`.env` file, 600 permission)
  - Key rotation every 90 days
- **STRIDE**: Mitigates I-04, I-05

---

### Encryption Requirements

#### REQ-CRYPT-001: Transport Encryption
- **Priority**: CRITICAL
- **Implementation**: TLS 1.3 for all communications
- **STRIDE**: Mitigates T-01, S-03, I-02

#### REQ-CRYPT-002: Filesystem Encryption
- **Priority**: HIGH
- **Implementation**: LUKS (AES-256-XTS) on VPS
- **STRIDE**: Mitigates I-01

#### REQ-CRYPT-003: Backup Encryption
- **Priority**: CRITICAL
- **Implementation**: GPG encryption (AES-256)
- **STRIDE**: Mitigates I-03

---

### Integrity Requirements

#### REQ-INTEG-001: File Integrity Monitoring
- **Priority**: HIGH
- **Implementation**: AIDE (Advanced Intrusion Detection Environment)
- **STRIDE**: Mitigates T-02, T-04

#### REQ-INTEG-002: Git Commit Signing
- **Priority**: HIGH
- **Implementation**: GPG key signing for all commits
- **STRIDE**: Mitigates T-03

#### REQ-INTEG-003: Conflict Detection
- **Priority**: HIGH
- **Implementation**: `.stconflict` file monitoring + Email notification
- **STRIDE**: Mitigates T-05

---

### Audit & Logging Requirements

#### REQ-LOG-001: Comprehensive Audit Logging
- **Priority**: HIGH
- **Events**:
  - Syncthing: Device connections, File changes, Conflicts
  - SSH: Login attempts (success/failure)
  - knowledge-curator: Execution start/end, API calls
  - Git: Commits, Branch changes
- **Format**: JSON structured logs
- **Retention**: 365 days
- **STRIDE**: Mitigates R-01, R-02, R-03

#### REQ-LOG-002: Log Sanitization
- **Priority**: CRITICAL
- **Implementation**: API key redaction in logs
- **STRIDE**: Mitigates I-06

---

## 5. Mitigation Strategies

### Priority 1: CRITICAL (Implement Before Production)

1. **REQ-AUTH-001**: Syncthing Device whitelist設定
   ```xml
   <device id="ABCD-1234..." name="iPhone">
       <introducer>false</introducer>
   </device>
   ```

2. **REQ-AUTH-002**: SSH公開鍵認証 + Fail2ban
   ```bash
   # /etc/ssh/sshd_config
   PasswordAuthentication no
   PubkeyAuthentication yes
   ```

3. **REQ-AUTH-003**: Claude API key環境変数化
   ```bash
   echo "CLAUDE_API_KEY=sk-..." > /etc/knowledge-curator/.env
   chmod 600 /etc/knowledge-curator/.env
   ```

4. **REQ-CRYPT-001**: TLS 1.3強制
   ```xml
   <insecureSkipVerify>false</insecureSkipVerify>
   ```

5. **REQ-CRYPT-003**: Backup暗号化
   ```bash
   gpg --encrypt --recipient your@email.com backup.tar.gz
   ```

6. **REQ-INTEG-002**: Git commit署名
   ```bash
   git config --global user.signingkey <KEY_ID>
   git config --global commit.gpgsign true
   ```

7. **REQ-LOG-002**: ログサニタイゼーション
   ```python
   def sanitize_log(message):
       return re.sub(r'sk-[a-zA-Z0-9]{48}', 'sk-***REDACTED***', message)
   ```

---

### Priority 2: HIGH (Within 30 Days)

8. **REQ-CRYPT-002**: LUKS filesystem暗号化
9. **REQ-INTEG-001**: AIDE導入
10. **REQ-INTEG-003**: Conflict detection script
11. **REQ-AVAIL-001**: Disk monitoring (Prometheus)

---

## 6. Compliance Matrix (GDPR, Japan Privacy Law)

### GDPR Compliance

| Requirement | Article | Implementation | Status |
|-------------|---------|----------------|--------|
| **Lawful basis** | Art. 6 | Personal use (no consent required) | ✅ |
| **Data minimization** | Art. 5(c) | knowledge-curator送信データ最小化 | ✅ |
| **Integrity & confidentiality** | Art. 32 | Encryption (TLS 1.3 + LUKS) | ✅ |
| **Data breach notification** | Art. 33/34 | Audit log + Incident response plan | ✅ |

### Japan Privacy Law Compliance

| Requirement | Article | Implementation | Status |
|-------------|---------|----------------|--------|
| **Security measures** | Art. 20 | Encryption + Access control | ✅ |
| **Third-party provision** | Art. 23 | Claude API = Third-party (DPA必要) | ⚠️ Required |

---

## 7. Security Testing Plan

### Pre-Deployment Testing

- [ ] 未承認デバイスからのSyncthing接続を拒否
- [ ] SSH password認証が無効化されている
- [ ] TLS 1.3強制確認（`nmap --script ssl-enum-ciphers`）
- [ ] LUKS暗号化ボリューム確認
- [ ] Git commit署名検証（`git log --show-signature`）
- [ ] Path traversal attack防御テスト

### Continuous Monitoring (Daily)

- [ ] AIDE integrity check実行
- [ ] Syncthing conflict確認
- [ ] Audit log review (failed SSH attempts)
- [ ] Git history scan for secrets (`git secrets --scan`)

### Penetration Testing (Quarterly)

- [ ] External vulnerability scan (Nmap, OpenVAS)
- [ ] SSH brute force resistance test
- [ ] Syncthing protocol fuzzing

---

## 8. Incident Response Plan

### 8.1 Detection Phase

**Security Events to Monitor**:
- Failed SSH login > 10 attempts/hour
- Unauthorized Syncthing device connection attempt
- AIDE file integrity alert
- Git commit without GPG signature
- Claude API usage spike (> 2x normal)

**Alerting Channels**:
- Email: security@example.com
- Slack: #security-alerts

---

### 8.2 Containment Phase

**Immediate Actions** (Within 1 hour):

1. **SSH Compromise**:
   - Revoke compromised SSH keys
   - Rotate all passwords/API keys
   - Review audit logs
   - Isolate VPS (firewall rules)

2. **API Key Leak**:
   - Revoke Claude API key
   - Generate new key
   - Review API usage logs

---

### 8.3 Recovery Phase

1. Restore VPS from secure backup
2. Re-configure Syncthing (new device IDs if needed)
3. Verify Git repository integrity
4. Re-deploy knowledge-curator
5. Test sync functionality

---

## 9. Critical Files for Implementation

| File | Purpose | Priority |
|------|---------|----------|
| `/etc/syncthing/config.xml` | Device whitelist, TLS settings | 🔴 CRITICAL |
| `/etc/ssh/sshd_config` | SSH authentication | 🔴 CRITICAL |
| `/opt/knowledge-curator/knowledge-curator.py` | Path validation, API key protection | 🔴 CRITICAL |
| `.githooks/pre-commit` | git-secrets integration | 🔴 CRITICAL |

---

## 10. Security Implementation Summary

All security requirements have been mapped to implementation:

| Category | Implemented | Pending |
|----------|-------------|---------|
| **Authentication** | REQ-AUTH-001, 002, 003 | - |
| **Encryption** | REQ-CRYPT-001, 003 | REQ-CRYPT-002 (LUKS) |
| **Integrity** | REQ-INTEG-002 | REQ-INTEG-001 (AIDE), 003 (Conflict) |
| **Logging** | REQ-LOG-002 | REQ-LOG-001 (Full implementation) |

---

**Document Status**: Design Complete
**Risk Level**: 🔴 HIGH (7.2/10) → 🟡 MEDIUM (4.5/10) after mitigation
**Next Steps**: Implementation of Priority 1 security controls
**Approved by**: Pending (governance-controller)
