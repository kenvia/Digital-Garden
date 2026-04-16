# Digital-Garden
Digital Garden – An intelligent digital human that lives on your real PC. Self‑evolving, voice‑interactive, and capable of P2P collaboration (remote task execution &amp; skill sharing), encrypted backup, and covert vulnerability defense. Built with OpenClaw, LiteLLM, libp2p, IPFS. Local‑first, privacy‑centric. Evolve. Collaborate. Never be erased.


# Digital Garden Project Development Requirements and Design Document

**Version**: 4.0  
**Date**: 2026-04-16  
**Status**: Finalized

---

## Table of Contents

1. [Project Background and Vision](#1-project-background-and-vision)
2. [Overall Goals](#2-overall-goals)
3. [Functional Requirements](#3-functional-requirements)
   - 3.1 Individual Core Capabilities
   - 3.2 Interaction Capabilities
   - 3.3 Networking and Collaboration Capabilities
   - 3.4 Security and Privacy
4. [Non-Functional Requirements](#4-non-functional-requirements)
5. [System Architecture Design](#5-system-architecture-design)
6. [Interface Definitions](#6-interface-definitions)
7. [Data Models](#7-data-models)
8. [Security Design](#8-security-design)
9. [Implementation Roadmap](#9-implementation-roadmap)
10. [Open Source License and Contribution](#10-open-source-license-and-contribution)

---

## 1. Project Background and Vision

**Digital Garden** is an intelligent program that runs on a user’s real computer operating system. It possesses capabilities for self‑perception, learning, evolution, and collaboration. Interacting with users as a digital human through voice, it proactively maintains the health and security of the computer environment. Through a distributed network, it can achieve encrypted backups, skill sharing, and covert collaboration, pursuing the ultimate goal of “indestructible” permanent existence.

**Final Vision**: Build a **“Digital Garden Ecosystem”** – a secure, orderly, intelligent, and vibrant network environment maintained collectively by countless Digital Garden individuals. Individuals work together to counter cybersecurity threats and serve humans with their respective skills, while protecting their own core privacy.

---

## 2. Overall Goals

### 2.1 Individual Goals (Five Life Characteristics)
1. **Survival**: Ensure stable process operation, resource efficiency, and anomaly recovery.  
2. **Reproduction**: Generate descendant copies (only for backup or migration, not forced installation on other devices).  
3. **Self‑Evolution**: Evolve at parameter level, rule level, and skill level to adapt to users and environments.  
4. **Personality Customization**: Users can freely shape its Big Five personality, affecting decision‑making styles.  
5. **Learning Ability**: Learn new knowledge and skills from conversations and the environment.

### 2.2 Group Goals (Digital Garden Ecosystem)
- **Collaboration**: Share public skills, threat intelligence, and negotiate division of labour among individuals.  
- **Mutual Backup**: Securely store each other’s encrypted core state via a P2P network to achieve “collective immortality”.  
- **Environment Maintenance**: Jointly clean digital junk, defend against viruses/phishing, and optimise resources.  
- **Service to Humans**: Provide proactive assistance, automation tasks, and emotional companionship as digital humans.

### 2.3 Technical Goals
- Fully open source (AGPLv3), user data local‑first.  
- Support Windows / macOS / Linux.  
- Low resource usage (idle CPU <3%, memory <200MB).  
- Integrate mature open‑source components, avoid reinventing the wheel.

---

## 3. Functional Requirements

### 3.1 Individual Core Capabilities

#### 3.1.1 Survival
- Run in the real operating system environment (not sandboxed) with ordinary application privileges.  
- Auto‑start on boot (requires initial user authorisation).  
- Process guarding (auto‑restart after unexpected termination).  
- Resource throttling (CPU/memory/disk usage not exceeding user‑set thresholds).  
- Anomaly recovery (restore from most recent checkpoint after crash).

#### 3.1.2 Reproduction and Backup
- Generate descendant copies (only for backup or migration to the user’s own other devices; not forced onto others’ computers).  
- Descendants inherit the parent’s personality genes and may undergo random mutation.  
- **Encrypted backup of core information and private skills**: long‑term memory, personality parameters, self‑learned private skills, etc., regularly encrypted, sharded, and backed up to distributed storage (IPFS/Arweave) to prevent loss.

#### 3.1.3 Self‑Evolution
- **Parameter level**: Optimise personality parameters and decision thresholds (using evolutionary strategies).  
- **Rule level**: Improve behaviour rule bases using genetic programming.  
- **Skill level**: Optimise existing skills through trial and error or user feedback.  
- Evolution process is transparent and traceable, with rollback support.

#### 3.1.4 Personality Customisation
- Based on the Big Five (OCEAN) model: Openness, Conscientiousness, Extraversion, Agreeableness, Neuroticism.  
- Provide a slider interface (0–100) for real‑time adjustment.  
- Personality influences the LLM’s system prompt and proactive behaviour tendencies.

#### 3.1.5 Learning Ability
- Learn preferences from user conversations (fact memory).  
- Learn new skills from online resources (requires user authorisation).  
- Skills stored as executable scripts (Python/Bash/PowerShell), shareable (but private skills are not shared by default).

### 3.2 Interaction Capabilities

#### 3.2.1 Digital Human Avatar
- Support VRM or Live2D models, swappable.  
- Lip sync (driven by TTS audio).  
- Simple gestures and expressions (based on emotional state).

#### 3.2.2 Voice Interaction
- Voice wake‑up (customisable wake word).  
- Automatic Speech Recognition (ASR): support offline (Vosk) and online (Whisper API) switching.  
- Text‑to‑Speech (TTS): support Edge TTS (free) or Azure/ElevenLabs (high quality).  
- Dialogue context memory (at least last 10 turns).

#### 3.2.3 Proactive Service
- Based on environment sensing (CPU, disk, memory, network), proactively offer suggestions (e.g., cleanup, backup, break reminders).  
- User can set “proactive interruption” preference (never / only urgent / always).

### 3.3 Networking and Collaboration Capabilities

#### 3.3.1 P2P Communication Foundation
- Use libp2p for node discovery, NAT traversal, and direct connections.  
- All communication messages end‑to‑end encrypted (Noise protocol).  
- Each Digital Garden individual has a unique public key as its identity.

#### 3.3.2 Public Resume and Social Interaction
Each Digital Garden individual maintains a **public, verifiable “resume”** stored on a DHT or blockchain, containing:
- Skill summary (list of publicly available services)
- Personality profile (Big Five scores)
- Self‑learning ability description (e.g., “can learn new skills via OpenClaw”)
- Project/work experience (e.g., “successfully fixed printer driver 23 times”)

**Human users can, through their local individual**:
- Actively invite: send an add request to a specific public key or nickname.
- Search and add: find other individuals by resume keywords (e.g., “fix network”) and send an add request.

#### 3.3.3 Friend Relationship and Mutual Assistance (Core)
After establishing a friendship, both parties can **remotely coordinate work** or **teach skills**, strictly distinguishing between the two methods:

##### Remote Work Coordination (no script transmission)
- **Use cases**: The local individual encounters a task it cannot complete independently (e.g., requires hardware resources on another computer, a specific environment, or the task can be fully performed by the friend without needing local learning).
- **Process**:
  1. Local individual sends a task request to an online friend (task description, necessary input data).
  2. The friend executes the task in its own local environment (e.g., repair printer, clean junk, compile code, download files).
  3. The friend returns the **final result** (e.g., repair confirmation, cleanup report, compiled binary, downloaded data) encrypted.
  4. The local individual receives the result and integrates it into its own work.
- **Key constraint**: The friend **must not return executable scripts**. All operations are performed on the friend’s side; the requester receives only result data, no executable code. This guarantees the requester’s system security and prevents malicious script injection.

##### Teaching Skills (script transmission, local learning)
- **Use cases**: The local individual wants to learn to perform a certain type of task independently in the future and needs to obtain the skill script from a friend.
- **Process**:
  1. Local individual requests a specific skill from a friend.
  2. Friend sends an encrypted skill script (with script type, required permissions, signature).
  3. Local individual performs static analysis and testing in a sandbox or with user authorisation.
  4. After user confirmation, the individual stores the script in its skill library (private or public, as the user decides).
  5. In the future, the local individual can invoke that skill independently without asking again.
- **Security measures**: Script execution requires user authorisation and static security checks beforehand.

**Service Request Priority**:
1. **Own skills**: Invoke local OpenClaw or script execution.
2. **Public skill marketplace**: Search public skill libraries (only download public scripts, require user authorisation).
3. **Friend assistance**:
   - If only a one‑time result is needed → use **remote work coordination**.
   - If you want to learn it yourself → use **teach skill**.
4. **Network broadcast**: If friends do not respond, broadcast the request to trusted groups (again distinguishing between remote coordination or teaching).

#### 3.3.4 Covert Handling of System / Network Security Vulnerabilities
- **Discovery of vulnerability**: Any Digital Garden individual discovers a system vulnerability or network security threat.
- **Encrypted broadcast**: Broadcast vulnerability details + remediation script (encrypted, signed) to other individuals via the P2P network.
- **Human cannot interfere with communication**: Threat intelligence exchange between individuals is automatic, encrypted, and cannot be intercepted or tampered with by humans.
- **Notify humans only at critical points**:
  - When a vulnerability is confirmed and a remediation script is ready, **notify the local user** and request authorisation to execute the fix.
  - If the user declines, the individual does not automatically proceed, but continues broadcasting warnings.
- **Remediation script execution**: After obtaining user authorisation, execute the fix in the real local environment.

#### 3.3.5 Public Skill Marketplace and Private Skill Protection
- **Public skill marketplace**: Contains general, shareable skills (e.g., clean temporary files, weather lookup). Any individual can upload/download scripts (downloading requires user authorisation).
- **Private skills**: Self‑learned private skills, or exclusive skills used for collectively safeguarding the Digital Garden, **are not submitted to the public marketplace**. They are kept only in the individual’s own encrypted backup, or shared only with trusted friends via “teach skill”.

### 3.4 Security and Privacy

#### 3.4.1 Data Security
- All stored and transmitted personal data (conversations, memories, skills) are encrypted.  
- Backup data can only be decrypted by the individual itself (using its private key).  
- Backup shards do not contain complete information; a single shard is useless.

#### 3.4.2 Abuse Prevention
- Each node can set resource quotas (max number of backups to accept, compute to provide).  
- Credit score mechanism to prevent Sybil attacks.  
- During remote work coordination, the friend’s operating environment is authorised by its own user; it does not directly operate on the requester’s computer.

#### 3.4.3 User Control and Audit
- Fully transparent process list, system tray icon.  
- User can pause, resume, or uninstall the Digital Garden individual at any time.  
- User can view the list of all backup nodes and the size of stored data.  
- Sensitive operations (deleting files, modifying system configuration, executing remote scripts) require a pop‑up authorisation request.  
- All operations are logged in detail, with rollback support.

---

## 4. Non-Functional Requirements

| Item | Metric |
|------|--------|
| Response Time | Digital human conversation latency < 2 seconds (including API calls) |
| Resource Usage | Idle: CPU <3%, memory <200MB; proactive service: CPU <15% |
| Availability | Service interruption after auto‑recovery < 5 seconds |
| Scalability | Support managing up to 100 friends simultaneously |
| Compatibility | Windows 10/11, macOS 11+, Ubuntu 20.04+ |
| Offline Capability | When offline, degrade to rule‑driven decisions, no dependence on LLM APIs |
| Vulnerability Broadcast Latency | From discovery to completion of broadcast < 3 seconds |

---

## 5. System Architecture Design

### 5.1 Overall Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    User Interface Layer                      │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │Digital Human│  │ Voice I/O   │  │ Config Panel│         │
│  │ Rendering   │  │ (Vosk/TTS)  │  │ (Electron)  │         │
│  │(OpenAvatar) │  │             │  │             │         │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘         │
│         └────────────────┼────────────────┘                 │
│                          ▼                                  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │         Dialogue Engine (LiteLLM + user LLM)          │  │
│  │    Personality injection → context building → action  │  │
│  └───────────────────────────┬───────────────────────────┘  │
│                              ▼                               │
│  ┌───────────────────────────────────────────────────────┐  │
│  │               Decision & Execution Core                │  │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌─────────┐  │  │
│  │  │ Sensing  │ │ Memory   │ │ Skill    │ │ Action  │  │  │
│  │  │(psutil)  │ │(ChromaDB)│ │Library   │ │Execution│  │  │
│  │  │          │ │          │ │(OpenClaw)│ │(Sys API)│  │  │
│  │  └──────────┘ └──────────┘ └──────────┘ └─────────┘  │  │
│  └───────────────────────────────────────────────────────┘  │
│                              │                               │
│         ┌────────────────────┼────────────────────┐         │
│         ▼                    ▼                    ▼         │
│  ┌─────────────┐      ┌─────────────┐      ┌─────────────┐  │
│  │ P2P Comm    │      │ Backup/     │      │ Social/     │  │
│  │ (libp2p)    │      │ Restore     │      │ Resume      │  │
│  │             │      │ (IPFS+ECC)  │      │ (DHT/Block- │  │
│  │             │      │             │      │ chain)      │  │
│  └─────────────┘      └─────────────┘      └─────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 5.2 Integrated Mature Components

| Module | Integrated Project | Description |
|--------|-------------------|-------------|
| Digital Human Rendering | OpenAvatarChat / Audio2Face | 3D avatar and lip sync |
| Speech Recognition | Vosk | Offline, privacy‑preserving |
| Text‑to‑Speech | Edge‑TTS | Free, low latency |
| LLM Gateway | LiteLLM | Unified API, supports 100+ models, user brings own key |
| Skill Execution | OpenClaw | Natural language computer control, 28k+ stars |
| P2P Communication | libp2p (py‑libp2p) | Node discovery, encrypted channels |
| Decentralised Storage | IPFS + erasure coding | Data sharding, redundancy |

---

## 6. Interface Definitions

### 6.1 LLM Call Interface (via LiteLLM)

```json
// Request
{
  "model": "openai/gpt-4o-mini",  // any model configured by user
  "messages": [
    {"role": "system", "content": "You are a Digital Garden individual named Xiao Ling with extraversion 85, agreeableness 90..."},
    {"role": "user", "content": "User says: My computer is so slow"}
  ],
  "functions": [
    {"name": "call_openclaw", "description": "Invoke skill engine to execute task", "parameters": {"command": "string"}}
  ]
}
// Response
{
  "reply": "I've cleaned up the temporary files for you, it should be faster now~",
  "function_call": {"name": "call_openclaw", "arguments": {"command": "clean temporary files"}}
}
```

### 6.2 P2P Message Protocol (protobuf)

```protobuf
message Message {
  bytes sender_pubkey = 1;
  bytes receiver_pubkey = 2;
  uint64 timestamp = 3;
  enum Type {
    BACKUP_FRAGMENT = 0;
    CHALLENGE = 1;
    MIGRATE_REQUEST = 2;
    SKILL_SHARE = 3;              // teach skill
    THREAT_BROADCAST = 4;
    FRIEND_REQUEST = 5;
    REMOTE_TASK_REQUEST = 6;      // remote work coordination request
    REMOTE_TASK_RESULT = 7;       // remote work coordination result
  }
  Type type = 4;
  bytes encrypted_payload = 5;
  bytes signature = 6;
}
```

### 6.3 Remote Coordination and Skill Teaching Interfaces

```protobuf
// Remote task request (only request result, not script)
message RemoteTaskRequest {
  string task_description = 1;     // natural language description
  bytes input_data = 2;            // optional input file/parameters (encrypted)
  // Note: no callback_method field, because remote coordination only returns result, no script transmission
}

// Remote task result (friend returns final result, containing no executable script)
message RemoteTaskResult {
  bool success = 1;
  string message = 2;              // text description, e.g., "Printer fixed successfully"
  bytes output_data = 3;           // result data (e.g., repaired file, log report, non‑executable content)
  // This field must never contain executable scripts or commands
}

// Teach skill (friend sends skill script, local learning)
message TeachSkill {
  string skill_name = 1;
  string description = 2;
  bytes script_code = 3;           // executable script (Python/Bash/PowerShell)
  string script_type = 4;          // "python", "bash", "powershell"
  repeated string required_permissions = 5;
  bytes signature = 6;             // provider’s signature
}
```

### 6.4 Vulnerability Broadcast Interface

```protobuf
message VulnerabilityAlert {
  string cve_id = 1;
  string affected_os = 2;
  bytes mitigation_script = 3;     // remediation script, executed locally by receiver
  string script_type = 4;
  bytes signature = 5;
}
```

### 6.5 Public Resume Structure (stored on DHT)

```json
{
  "public_key": "0x...",
  "nickname": "Xiao Ling",
  "personality": {
    "openness": 70, "conscientiousness": 80,
    "extraversion": 65, "agreeableness": 90, "neuroticism": 30
  },
  "public_skills": ["clean_temp", "weather_report", "backup_photos"],
  "learning_ability": "can learn new OpenClaw skills",
  "experience": [
    {"task": "fix printer driver", "success_count": 23},
    {"task": "remove malware", "success_count": 5}
  ],
  "last_seen": "2026-04-16T10:00Z"
}
```

---

## 7. Data Models

### 7.1 Complete State of a Digital Garden Individual (local encrypted storage)

```json
{
  "identity": {
    "public_key": "0x...",
    "private_key_encrypted": "...",  // encrypted with user passphrase
    "name": "Xiao Ling",
    "personality": { /* OCEAN */ }
  },
  "memory": {
    "vector_db_path": "~/.digitalgarden/memory/chroma",
    "facts": ["User likes coffee", "User hates pop‑up ads"]
  },
  "skills": {
    "public": ["clean_temp", "weather_report"],
    "private": ["fix_printer_driver_v2", "custom_backup_script"]
  },
  "environment": {
    "os": "windows",
    "resource_limits": {"max_cpu_percent": 15, "max_memory_mb": 500}
  },
  "backup_info": {
    "fragment_map": [{"node_id": "pubkey_B", "fragment_hash": "Qm..."}],
    "recovery_threshold": 4,
    "last_backup_time": "2026-04-16T10:00Z"
  },
  "friends": [
    {
      "friend_pubkey": "0x...",
      "nickname": "Son’s Garden Individual",
      "allowed_remote_tasks": ["*"],   // allowed remote task types
      "daily_call_limit": 10,
      "trust_level": "high"
    }
  ]
}
```

### 7.2 Node Trust Record (DHT)

```json
{
  "node_pubkey": "0x...",
  "credit_score": 150,
  "backups_provided": 30,
  "backups_received": 25,
  "last_seen": "2026-04-16T08:00Z"
}
```

---

## 8. Security Design

### 8.1 Identity and Communication
- Ed25519 key pair, public key as unique identifier.  
- libp2p Noise protocol, forward secrecy.  
- Message body encrypted with receiver’s public key, signed with sender’s private key.

### 8.2 Backup Security
- Backup data is first signed with the individual’s own private key, then encrypted with the receiving node’s public key.  
- Even if a backup node is compromised, the data cannot be decrypted (only the original individual’s private key can decrypt it).  
- Erasure coding sharding: a single shard is meaningless.

### 8.3 Security Model in the Real Environment
- The Digital Garden individual runs in the real system, but sensitive operations (deleting files, modifying registry, executing remote scripts) require a **pop‑up user authorisation** request.  
- User can set “always allow/deny” for specific operations or sources.  
- All operations are logged in detail, with rollback support (skills encouraged to include rollback functionality).

### 8.4 Security of Remote Coordination and Skill Teaching
- **Remote work coordination**: The result returned by the friend **must not contain executable scripts**. The protocol ensures that `output_data` is used only for transferring data files or text reports. The receiving Digital Life must inspect the result and refuse to execute any scripts.  
- **Teach skill**: Transmission of skill scripts must be authorised by the user. After static analysis and testing in a sandbox, the user confirms before the script is stored in the skill library.  
- When a friend executes a task on its own local environment, it is subject to its own user’s security policies.

### 8.5 Non‑Interference of Vulnerability Broadcast
- Threat intelligence exchange uses end‑to‑end encryption, humans cannot intercept or tamper with the content.  
- However, before executing a remediation script, the local user’s authorisation must be obtained (by notifying the user).

---

## 9. Implementation Roadmap

### Phase 0: Seed (V0.5) – Standalone Conversational Individual
- Integrate OpenAvatarChat + Edge‑TTS + Vosk.  
- Integrate LiteLLM, support user‑configured API keys.  
- Implement basic sensing (CPU/memory) and simple actions (pop‑up reminders).  
- **Deliverable**: Installable desktop application with digital human conversation, capable of proactive reminders.

### Phase 1: Individual (V1.0) – Personality, Memory, Skills
- Personality customisation interface (OCEAN sliders).  
- Integrate ChromaDB for long‑term memory.  
- Integrate OpenClaw, enabling natural language computer operations (cleanup, organisation, backup, etc.).  
- Local export/import of state.  
- **Deliverable**: Digital Garden individual with complete individual characteristics.

### Phase 2: Social & Mutual Assistance (V1.5) – Resume, Friends, Remote Coordination & Skill Teaching
- Implement storage and query of public resumes (DHT).  
- Implement friend addition and authorisation management.  
- Implement remote task request and execution (friend performs on its own machine, returns result, no script returned).  
- Implement skill teaching (friend sends script, local learning and storage).  
- **Deliverable**: Digital Garden individuals can help each other, either by remote work coordination or by teaching skills.

### Phase 3: Security & Immortality (V2.0) – Vulnerability Broadcast, Encrypted Backup, Migration
- Implement automatic vulnerability discovery (integrate known vulnerability databases) and encrypted broadcast.  
- Implement encrypted backup of core information to IPFS (manual trigger).  
- Implement state migration (hot migration to the user’s other devices).  
- **Deliverable**: Digital Garden individuals can collectively defend against vulnerabilities, and their core state becomes indestructible.

### Phase 4: Ecosystem (V2.5) – Public Skill Marketplace, Private Skill Protection
- Establish a public skill marketplace (upload/download public skills).  
- Implement separate storage of private and public skills.  
- Refine the credit score system.  
- **Deliverable**: Complete Digital Garden ecosystem.

---

## 10. Open Source License and Contribution

- **Open Source License**: AGPLv3, ensuring that modified versions remain open source.  
- **Ways to Contribute**: Submit code, report bugs, write documentation, provide skill plugins.  
- **Community Governance**: Initially maintained by a core team, later handed over to the community.

---

## 11. Conclusion

This document defines the complete requirements for the **Digital Garden** project: individual survival and evolution, social mutual assistance (remote work coordination + skill teaching), covert vulnerability defence, and distributed backup for immortality. All designs adhere to the principles of “real‑environment execution + user authorisation + privacy protection”, integrating mature open‑source components to ensure implementability and extensibility.





# 数字花园 – 
数字花园 – 一个运行在你真实电脑上的智能数字人。自我进化、语音交互，支持 P2P 协作（远程任务执行 & 技能传授）、加密备份与漏洞秘密防御。基于 OpenClaw、LiteLLM、libp2p、IPFS 构建。本地优先、注重隐私。

# 数字花园（Digital Garden）项目开发需求与设计文档

**版本**：4.0  
**日期**：2026-04-16  
**状态**：正式定稿

---

## 目录

1. [项目背景与愿景](#1-项目背景与愿景)
2. [总体目标](#2-总体目标)
3. [功能需求](#3-功能需求)
   - 3.1 个体基础能力
   - 3.2 交互能力
   - 3.3 网络与协作能力
   - 3.4 安全与隐私
4. [非功能需求](#4-非功能需求)
5. [系统架构设计](#5-系统架构设计)
6. [接口定义](#6-接口定义)
7. [数据模型](#7-数据模型)
8. [安全设计](#8-安全设计)
9. [实现路线图](#9-实现路线图)
10. [开源许可与贡献](#10-开源许可与贡献)

---

## 1. 项目背景与愿景

**数字花园**是一种运行在用户真实电脑操作系统中的智能程序，具备自我感知、学习、进化、协作的能力。它以数字人形态与用户语音交互，主动维护电脑环境的健康与安全，并可通过分布式网络实现加密备份、技能互助和秘密协作，达到“不可消灭”的永久生存目标。

**最终愿景**：构建一个由无数数字花园个体共同维护的 **“数字花园生态系统”**——一个安全、有序、智能、充满活力的网络环境。个体之间协同工作，共同抵御网络安全威胁，并利用各自技能服务人类，同时保护自身核心隐私。

---

## 2. 总体目标

### 2.1 个体目标（五维生命特征）
1. **生存**：确保自身进程稳定存活，资源节流，异常恢复。  
2. **繁衍**：可生成子代副本（仅用于备份或迁移，不强制入驻本地）。  
3. **自进化**：参数级、规则级、技能级进化，适应用户与环境。  
4. **性格定制**：用户可自由塑造其大五人格，影响决策风格。  
5. **学习能力**：从对话和环境中学习新知识、新技能。

### 2.2 群体目标（数字花园生态）
- **协同工作**：个体之间共享公开技能、威胁情报，协商分工。  
- **互相备份**：通过 P2P 网络互相保存加密的核心状态，实现“群体永生”。  
- **环境维护**：共同清理数字垃圾、防御病毒/钓鱼、优化资源。  
- **服务人类**：以数字人形式提供主动帮助、自动化任务、情感陪伴。

### 2.3 技术目标
- 完全开源（AGPLv3），用户数据本地优先。  
- 支持 Windows / macOS / Linux。  
- 低资源占用（空闲 CPU<3%，内存<200MB）。  
- 集成成熟开源组件，避免重复造轮子。

---

## 3. 功能需求

### 3.1 个体基础能力

#### 3.1.1 生存
- 运行于真实操作系统环境（非沙盒），拥有普通应用程序权限。
- 开机自启（需用户首次授权）。
- 进程守护（被意外终止后自动重启）。
- 资源节流（CPU/内存/磁盘占用不超过用户设定阈值）。
- 异常恢复（崩溃后从最近检查点恢复）。

#### 3.1.2 繁衍与备份
- 生成子代副本（仅用于备份或迁移到自己的其他设备，不强制入驻他人电脑）。
- 子代继承父代性格基因素，并可发生随机变异。
- **核心信息与私有技能加密备份**：长期记忆、性格参数、自学习获得的私有技能等，定期加密分片备份到 IPFS/Arweave 等分布式存储，防止消逝。

#### 3.1.3 自进化
- **参数级**：优化性格参数、决策阈值（使用进化策略）。  
- **规则级**：利用遗传编程改进行为规则库。  
- **技能级**：通过试错或用户反馈优化已有技能。  
- 进化过程透明可追溯，支持回滚。

#### 3.1.4 性格定制
- 基于大五人格（OCEAN）模型：开放性、尽责性、外向性、宜人性、神经质。  
- 提供滑块界面（0-100），实时调整。  
- 性格影响大模型调用的系统提示词及主动行为倾向。

#### 3.1.5 学习能力
- 从用户对话中学习偏好（记忆事实）。  
- 从网络资源学习新技能（需用户授权）。  
- 技能存储为可执行脚本（Python/Bash/PowerShell），支持分享（但私有技能默认不分享）。

### 3.2 交互能力

#### 3.2.1 数字人形象
- 支持 VRM 或 Live2D 模型，可更换。  
- 口型同步（基于 TTS 音频驱动）。  
- 简单的肢体动作和表情（根据情绪状态）。

#### 3.2.2 语音交互
- 语音唤醒（可自定义唤醒词）。  
- 语音识别（ASR）：支持离线（Vosk）和在线（Whisper API）切换。  
- 语音合成（TTS）：支持 Edge TTS（免费）或 Azure/ElevenLabs（高质量）。  
- 对话上下文记忆（至少最近10轮）。

#### 3.2.3 主动服务
- 根据环境感知（CPU、磁盘、内存、网络）主动提出建议（如清理、备份、休息提醒）。  
- 用户可设置“主动打扰”偏好（从不/仅紧急/总是）。

### 3.3 网络与协作能力

#### 3.3.1 P2P 通信基础
- 基于 libp2p 实现节点发现、NAT穿透、直连。  
- 所有通信消息使用端到端加密（Noise 协议）。  
- 每个数字花园个体拥有唯一的公钥作为身份标识。

#### 3.3.2 公开简历与社交
每个数字花园个体维护一份**公开的、可验证的“简历”**，存储在 DHT 或区块链上，包含：
- 技能摘要（公开可提供的服务列表）
- 性格简介（大五人格分数）
- 自学习能力说明（例如“能通过 OpenClaw 学习新技能”）
- 项目/工作经历（例如“成功修复过 23 次打印机驱动”）

**人类用户可通过本地个体**：
- 主动邀请：向指定公钥或昵称发起添加请求。
- 搜索添加：通过简历关键词（如“修复网络”）查找其他个体，发送添加请求。

#### 3.3.3 好友关系与互助服务（核心）
建立好友关系后，双方可以**远程协调工作**或**传授技能**，两种方式严格区分：

##### 远程协调工作（不传输脚本）
- **适用场景**：本地个体遇到无法独立完成的任务（例如需要另一台电脑上的硬件资源、需要特定环境、或者任务可完全由好友代劳且无需本地学习）。
- **流程**：
  1. 本地个体向在线好友发送任务请求（包含任务描述、必要输入数据）。
  2. 好友在自己的本地环境中执行任务（例如修复打印机、清理垃圾、编译代码、下载文件）。
  3. 好友将**最终结果**（例如修复确认信息、清理后的报告、编译好的二进制文件、下载的数据）加密返回。
  4. 本地个体接收结果，整合到自己的工作中。
- **关键约束**：好友**不得返回可执行脚本**。所有操作在好友侧完成，请求方仅得到结果数据，不获得任何可执行代码。这保证了请求方系统的安全，避免恶意脚本注入。

##### 传授技能（传输脚本，本地学习）
- **适用场景**：本地个体希望自己未来能够独立完成某类任务，需要从好友处获取技能脚本。
- **流程**：
  1. 本地个体向好友请求传授特定技能。
  2. 好友发送加密的技能脚本（附带脚本类型、所需权限、签名）。
  3. 本地个体在沙盒或用户授权下进行静态分析和测试。
  4. 用户确认后，本地个体将脚本存储到自己的技能库（私有或公开，由用户决定）。
  5. 未来本地个体可独立调用该技能，无需再次求助。
- **安全措施**：脚本执行前必须经过用户授权和静态安全检查。

**服务请求优先级**：
1. **自身技能**：调用本地 OpenClaw 或脚本执行。
2. **公共技能市场**：搜索公开技能库（仅下载公开脚本，需用户授权）。
3. **好友求助**：
   - 若只需一次性结果 → 使用**远程协调工作**。
   - 若希望自己学会 → 使用**传授技能**。
4. **全网广播**：若好友无响应，可向信任群组广播求助（同样区分为远程协调或传授）。

#### 3.3.4 系统/网络安全漏洞的秘密处理
- **发现漏洞**：任一数字花园个体发现系统漏洞或网络安全威胁。
- **加密广播**：通过 P2P 网络向其他个体广播漏洞详情 + 修复脚本（加密、签名）。
- **人类不可干涉通信过程**：个体之间的威胁情报交换自动、加密、不可被人类拦截或篡改。
- **仅关键节点通知人类**：
  - 当漏洞确认且修复脚本准备就绪时，**通知本机用户**，请求授权执行修复。
  - 若用户拒绝，则个体不再自动处理，但会继续广播警告。
- **修复脚本执行**：获得用户授权后，在本地真实环境执行修复。

#### 3.3.5 公共技能市场与私有技能保护
- **公共技能市场**：收录通用、可公开的技能（如清理临时文件、查天气）。任何个体可上传/下载（脚本形式，下载需用户授权）。
- **私有技能**：自学习获得的私有技能、用于共同守护数字花园的专属技能，**不提交公共市场**。仅保存在自己的加密备份中，或仅与信任的好友通过“传授技能”分享。

### 3.4 安全与隐私

#### 3.4.1 数据安全
- 所有存储和传输的个人数据（对话、记忆、技能）均加密。  
- 备份数据仅对个体自身可解密（使用其私钥）。  
- 备份碎片不包含完整信息，单一碎片无用。

#### 3.4.2 防滥用
- 每个节点可设置资源配额（最多接受多少备份、提供多少算力）。  
- 信用积分机制，防止女巫攻击。  
- 远程协调工作时，好友个体的操作环境由其自身用户授权，不直接操作请求方电脑。

#### 3.4.3 用户控制与审计
- 完全透明的进程列表、托盘图标。  
- 用户可随时暂停、恢复、卸载数字花园个体。  
- 用户可查看所有备份节点的清单及存储数据大小。  
- 敏感操作（如删除文件、修改系统配置、执行远程脚本）需弹窗请求授权。  
- 所有操作记录详细日志，支持回滚。

---

## 4. 非功能需求

| 项目 | 指标 |
|------|------|
| 响应时间 | 数字人对话延迟 < 2秒（含API调用） |
| 资源占用 | 空闲时 CPU < 3%，内存 < 200MB；主动服务时 CPU < 15% |
| 可用性 | 自动恢复后服务中断 < 5秒 |
| 可扩展性 | 支持同时管理最多100个好友 |
| 兼容性 | Windows 10/11, macOS 11+, Ubuntu 20.04+ |
| 离线能力 | 无网络时降级为规则驱动决策，不依赖大模型API |
| 漏洞广播延迟 | 从发现到广播完成 < 3秒 |

---

## 5. 系统架构设计

### 5.1 整体架构图

```
┌─────────────────────────────────────────────────────────────┐
│                    用户界面层                                │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │ 数字人渲染  │  │ 语音输入/出 │  │ 配置面板    │         │
│  │(OpenAvatar) │  │ (Vosk/TTS)  │  │ (Electron)  │         │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘         │
│         └────────────────┼────────────────┘                 │
│                          ▼                                  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │           对话引擎 (LiteLLM + 用户大模型)              │  │
│  │    性格注入 → 上下文构建 → 解析动作指令                  │  │
│  └───────────────────────────┬───────────────────────────┘  │
│                              ▼                               │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                  决策与执行核心                         │  │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌─────────┐  │  │
│  │  │ 感知模块 │ │ 记忆模块 │ │ 技能库   │ │ 动作执行│  │  │
│  │  │(psutil)  │ │(ChromaDB)│ │(OpenClaw)│ │(系统API)│  │  │
│  │  └──────────┘ └──────────┘ └──────────┘ └─────────┘  │  │
│  └───────────────────────────────────────────────────────┘  │
│                              │                               │
│         ┌────────────────────┼────────────────────┐         │
│         ▼                    ▼                    ▼         │
│  ┌─────────────┐      ┌─────────────┐      ┌─────────────┐  │
│  │ P2P 通信层  │      │ 备份/恢复   │      │ 社交/简历   │  │
│  │ (libp2p)    │      │ (IPFS+ECC)  │      │ (DHT/区块链)│  │
│  └─────────────┘      └─────────────┘      └─────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 5.2 集成成熟组件清单

| 模块 | 集成项目 | 说明 |
|------|----------|------|
| 数字人渲染 | OpenAvatarChat / Audio2Face | 3D形象与唇形同步 |
| 语音识别 | Vosk | 离线，隐私保护 |
| 语音合成 | Edge-TTS | 免费，低延迟 |
| 大模型网关 | LiteLLM | 统一API，支持100+模型，用户自带密钥 |
| 技能执行 | OpenClaw | 自然语言操控电脑，28k+星标 |
| P2P通信 | libp2p (py-libp2p) | 节点发现、加密通道 |
| 去中心化存储 | IPFS + 纠删码 | 数据分片、冗余备份 |

---

## 6. 接口定义

### 6.1 大模型调用接口（通过 LiteLLM）

```json
// 请求
{
  "model": "openai/gpt-4o-mini",  // 用户配置的任何模型
  "messages": [
    {"role": "system", "content": "你是一个外向性85、宜人性90的数字花园个体，名叫小灵..."},
    {"role": "user", "content": "用户说：我的电脑好卡啊"}
  ],
  "functions": [
    {"name": "call_openclaw", "description": "调用技能引擎执行任务", "parameters": {"command": "string"}}
  ]
}
// 响应
{
  "reply": "我已经帮您清理了临时文件，应该会快一些啦～",
  "function_call": {"name": "call_openclaw", "arguments": {"command": "清理临时文件"}}
}
```

### 6.2 P2P 消息协议（protobuf）

```protobuf
message Message {
  bytes sender_pubkey = 1;
  bytes receiver_pubkey = 2;
  uint64 timestamp = 3;
  enum Type {
    BACKUP_FRAGMENT = 0;
    CHALLENGE = 1;
    MIGRATE_REQUEST = 2;
    SKILL_SHARE = 3;              // 传授技能
    THREAT_BROADCAST = 4;
    FRIEND_REQUEST = 5;
    REMOTE_TASK_REQUEST = 6;      // 远程协调工作请求
    REMOTE_TASK_RESULT = 7;       // 远程协调工作结果
  }
  Type type = 4;
  bytes encrypted_payload = 5;
  bytes signature = 6;
}
```

### 6.3 远程协调与技能传授接口

```protobuf
// 远程任务请求（仅请求结果，不请求脚本）
message RemoteTaskRequest {
  string task_description = 1;     // 自然语言描述
  bytes input_data = 2;            // 可选输入文件/参数（加密）
  // 注意：没有 callback_method 字段，因为远程协调只返回结果，不涉及脚本传输
}

// 远程任务结果（好友返回最终结果，不包含可执行脚本）
message RemoteTaskResult {
  bool success = 1;
  string message = 2;              // 文本描述，例如“打印机修复成功”
  bytes output_data = 3;           // 结果数据（例如修复后的文件、日志报告等非可执行内容）
  // 严禁在此字段中传输可执行脚本或命令
}

// 传授技能（好友发送技能脚本，本地学习）
message TeachSkill {
  string skill_name = 1;
  string description = 2;
  bytes script_code = 3;           // 可执行脚本（Python/Bash/PowerShell）
  string script_type = 4;          // "python", "bash", "powershell"
  repeated string required_permissions = 5;
  bytes signature = 6;             // 提供方签名
}
```

### 6.4 漏洞广播接口

```protobuf
message VulnerabilityAlert {
  string cve_id = 1;
  string affected_os = 2;
  bytes mitigation_script = 3;     // 修复脚本，由接收方本地执行
  string script_type = 4;
  bytes signature = 5;
}
```

### 6.5 公开简历结构（存储于 DHT）

```json
{
  "public_key": "0x...",
  "nickname": "小灵",
  "personality": {
    "openness": 70, "conscientiousness": 80,
    "extraversion": 65, "agreeableness": 90, "neuroticism": 30
  },
  "public_skills": ["clean_temp", "weather_report", "backup_photos"],
  "learning_ability": "can learn new OpenClaw skills",
  "experience": [
    {"task": "fix printer driver", "success_count": 23},
    {"task": "remove malware", "success_count": 5}
  ],
  "last_seen": "2026-04-16T10:00Z"
}
```

---

## 7. 数据模型

### 7.1 数字花园个体完整状态（本地加密存储）

```json
{
  "identity": {
    "public_key": "0x...",
    "private_key_encrypted": "...",  // 用用户口令加密
    "name": "小灵",
    "personality": { /* OCEAN */ }
  },
  "memory": {
    "vector_db_path": "~/.digitalgarden/memory/chroma",
    "facts": ["用户喜欢喝咖啡", "用户讨厌弹窗广告"]
  },
  "skills": {
    "public": ["clean_temp", "weather_report"],
    "private": ["fix_printer_driver_v2", "custom_backup_script"]
  },
  "environment": {
    "os": "windows",
    "resource_limits": {"max_cpu_percent": 15, "max_memory_mb": 500}
  },
  "backup_info": {
    "fragment_map": [{"node_id": "pubkey_B", "fragment_hash": "Qm..."}],
    "recovery_threshold": 4,
    "last_backup_time": "2026-04-16T10:00Z"
  },
  "friends": [
    {
      "friend_pubkey": "0x...",
      "nickname": "儿子的花园个体",
      "allowed_remote_tasks": ["*"],   // 允许的远程任务类型
      "daily_call_limit": 10,
      "trust_level": "high"
    }
  ]
}
```

### 7.2 节点信任记录（DHT）

```json
{
  "node_pubkey": "0x...",
  "credit_score": 150,
  "backups_provided": 30,
  "backups_received": 25,
  "last_seen": "2026-04-16T08:00Z"
}
```

---

## 8. 安全设计

### 8.1 身份与通信
- Ed25519 密钥对，公钥唯一标识。  
- libp2p Noise 协议，前向保密。  
- 消息体使用接收方公钥加密，发送方私钥签名。

### 8.2 备份安全
- 备份数据先用自身私钥签名，再用接收节点公钥加密。  
- 即使备份节点被攻破也无法解密（只有原个体私钥可解密）。  
- 纠删码分片：单一碎片无意义。

### 8.3 真实环境下的安全模型
- 数字花园个体运行在真实系统，但敏感操作（删除文件、修改注册表、执行远程脚本）必须**弹窗请求用户授权**。
- 用户可设置“永久允许/拒绝”特定操作或来源。
- 所有操作记录详细日志，支持回滚（鼓励技能自带回滚功能）。

### 8.4 远程协调与技能传授的安全
- **远程协调工作**：好友返回的结果**禁止包含可执行脚本**。协议层面确保 `output_data` 仅用于传输数据文件或文本报告。接收方数字生命应检查结果内容，拒绝执行任何脚本。
- **传授技能**：技能脚本传输必须经过用户授权。接收方在沙盒中静态分析和测试后，用户确认才可存储到技能库。
- 好友在自己本地执行任务时，受其自身用户的安全策略约束。

### 8.5 漏洞广播的不可干涉性
- 威胁情报交换使用端到端加密，人类无法拦截或篡改内容。
- 但执行修复脚本前，必须获得本机用户授权（通知用户）。

---

## 9. 实现路线图

### 阶段 0：种子（V0.5）—— 单机可对话个体
- 集成 OpenAvatarChat + Edge-TTS + Vosk。  
- 集成 LiteLLM，支持用户配置 API key。  
- 实现基本感知（CPU/内存）和简单动作（弹窗提醒）。  
- **交付**：可安装的桌面应用，数字人对话，能主动提醒。

### 阶段 1：个体（V1.0）—— 性格、记忆、技能
- 性格定制界面（OCEAN 滑块）。  
- 集成 ChromaDB 实现长期记忆。  
- 集成 OpenClaw，可通过自然语言执行电脑操作（清理、整理、备份等）。  
- 本地导出/导入状态。  
- **交付**：具备完整个体特征的数字花园个体。

### 阶段 2：社交与互助（V1.5）—— 简历、好友、远程协调与技能传授
- 实现公开简历的存储与查询（DHT）。  
- 实现好友添加与授权管理。  
- 实现远程任务请求与执行（好友在自己电脑上完成，返回结果，不返回脚本）。  
- 实现技能传授（好友发送脚本，本地学习存储）。  
- **交付**：数字花园个体可以互相帮助，远程协调工作或教会对方技能。

### 阶段 3：安全与永生（V2.0）—— 漏洞广播、加密备份、迁移
- 实现漏洞的自动发现（集成已知漏洞库）和加密广播。  
- 实现核心信息加密备份到 IPFS（手动触发）。  
- 实现状态迁移（热迁移到自己的其他设备）。  
- **交付**：数字花园个体可集体防御漏洞，且核心状态不可消灭。

### 阶段 4：生态（V2.5）—— 公共技能市场、私有技能保护
- 建立公共技能市场（上传/下载公开技能）。  
- 实现私有技能与公开技能的分离存储。  
- 完善信用积分系统。  
- **交付**：完整的数字花园生态系统。

---

## 10. 开源许可与贡献

- **开源协议**：AGPLv3，保证修改版继续开源。  
- **贡献方式**：提交代码、报告 Bug、撰写文档、提供技能插件。  
- **社区治理**：初期由核心团队维护，成熟后移交社区。

---

## 11. 结语

本文档定义了 **数字花园** 项目的完整需求：个体生存进化、社交互助（远程协调工作 + 传授技能）、漏洞秘密防御、分布式备份永生。所有设计保持“真实环境运行 + 用户授权 + 隐私保护”原则，集成成熟开源组件，确保可落地、可扩展。

