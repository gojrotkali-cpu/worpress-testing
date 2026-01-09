# 🔐 WordPress Security & DDoS Testing Tool

[![Python Version](https://img.shields.io/badge/python-3.7%2B-blue)](https://www.python.org/)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Educational Use Only](https://img.shields.io/badge/Educational%20Use-Only-red)](https://en.wikipedia.org/wiki/Computer_Fraud_and_Abuse_Act)
[![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20macOS%20%7C%20Windows-lightgrey)](https://www.python.org/)

**A comprehensive security testing tool specifically designed for WordPress website owners to test their own websites' vulnerabilities and resilience against DDoS attacks.**

---

## ⚠️ **IMPORTANT LEGAL DISCLAIMER**

### **🚨 STRICT WARNING - READ CAREFULLY**

**This tool is designed for:**

✅ **ETHICAL & LEGAL USE ONLY**  
✅ **Testing YOUR OWN websites**  
✅ **Authorized penetration testing**  
✅ **Educational purposes**  
✅ **Security research with PERMISSION**

**🚫 ABSOLUTELY PROHIBITED:**

❌ **Testing websites you don't own**  
❌ **Testing without explicit written permission**  
❌ **Malicious attacks**  
❌ **Criminal activities**  
❌ **Violating Computer Fraud and Abuse Act (CFAA)**  

**⚠️ VIOLATIONS MAY RESULT IN:**
- Criminal charges
- Civil lawsuits
- Fines and imprisonment
- Permanent criminal record

**By using this tool, you accept FULL RESPONSIBILITY for your actions.**

---

## 📁 **Project Structure**
wordpress-ddos-tester/
│
├── wp-tester.py # Main testing tool (all-in-one)
├── config.json # Configuration settings
├── target_list.txt # List of your websites for testing
├── report.txt # Generated test results
└── README.md # This documentation

---

## 🎯 **Features**

### **🔍 Vulnerability Scanning**
- WordPress version detection
- XML-RPC pingback vulnerability check
- REST API exposure analysis
- Directory listing detection
- File exposure scanning
- Plugin/theme detection

### **🛡️ Security Testing**
- Login page security assessment
- CAPTCHA implementation check
- Rate limiting analysis
- Brute-force vulnerability testing
- User enumeration checks

### **⚡ DDoS/Stress Testing**
- Multi-threaded attack simulation
- Multiple endpoint targeting
- Resource exhaustion testing
- Performance degradation monitoring
- Server crash simulation

### **📊 Reporting**
- Detailed vulnerability reports
- Risk assessment and scoring
- Remediation recommendations
- Performance impact analysis
- Server status monitoring

---

## 🚀 **Quick Start**

### **1. Prerequisites**
```bash
# Ensure Python 3.7+ is installed
python3 --version

# Install required dependencies
pip install requests colorama
## Setup
# Clone or download the tool
git clone https://github.com/yourusername/wordpress-tester.git
cd wordpress-tester

# Make the tool executable (Linux/macOS)
chmod +x wp-tester.py

# Edit target_list.txt with YOUR websites
nano target_list.txt
## Edit config.json to customize testing parameters:
{
    "testing": {
        "default_duration": 30,
        "default_threads": 10,
        "max_requests_per_second": 50
    },
    "safety": {
        "auto_stop_on_crash": true,
        "target_whitelist": ["yourwebsite.com"]
    }
}
##  Run Basic Test
python3 wp-tester.py

# Follow the interactive menu:
# 1. Accept terms and conditions
# 2. Enter your website URL
# 3. Select test type (recommended: security test first)
# Run security scan only (safe, won't crash your site)
python3 wp-tester.py
# Choose: Quick test → Security scan
# Test your website's resilience
python3 wp-tester.py
# Choose: Quick test → DDoS simulation
# Duration: 30 seconds (start small)
# Threads: 10 (moderate load)
# Complete assessment
python3 wp-tester.py
# Choose: Run full penetration test
# 1. Get written permission from client
# 2. Add client's domain to target_whitelist in config.json
# 3. Run during maintenance window
# 4. Monitor server resources closely
# 5. Have recovery plan ready
# Add multiple sites to target_list.txt
https://client1-website.com
https://client2-website.com
https://client3-website.com

# Run batch testing
python3 wp-tester.py
# Choose: Test from target_list.txt
