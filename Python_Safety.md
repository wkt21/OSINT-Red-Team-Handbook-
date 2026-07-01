# Python Safety Scripts
 
1. Asset Inventory Scanner
#!/usr/bin/env python3
import os, sys
 
def scan_assets(root="."):
   assets = []
   patterns = [".py", ".yml", ".yaml", ".env", ".json", ".conf"]
   for r, _, files in os.walk(root):
       for f in files:
           if any(f.endswith(p) for p in patterns):
               assets.append(os.path.join(r, f))
   return assets
 
 
if __name__ == "__main__":
   inv = scan_assets(sys.argv[1] if len(sys.argv) > 1 else ".")
   with open("asset_inventory.txt", "w") as f:
       f.write("\n".join(inv))
   print(f"Found {len(inv)} assets")
 
 
# 2. Endpoint Validator
endpoints = ["/", "/admin", "/api", "/login", "/test"]
with open("endpoints.txt", "w") as f:
 
f.write("\n".join(f"https://your-target.example{e}\n" for e in endpoints))
 
 
 
Always run:
 bandit -r scripts/ .[realpython]
 
 
 
 
}Cloud & AI Risk Assessment (Extended)
 
Cloud environments introduce unique attack surfaces:
 
AWS/Azure/GCP Enumeration
Enumerate your test account (use test IAM user)
aws ec2 describe-instances --filters "Name=tag:Environment,Values=test"
az vm list --query "[?tags.Environment=='test']"
gcloud compute instances list --filter="labels.environment:test"
 
 
 
# Misconfiguration Checks
 
S3 Buckets: aws s3 ls | grep test-bucket
IAM Policies: aws iam list-policies --scope Local
Security Groups: nmap -sG --script aws-open-ports your-test-instance
 
 
 
 
# AI/ML Model Risks
 
•Data Poisoning: Test with known-malicious synthetic inputs
 
•Model Inversion: Query rate limits, response patterns
 
•Prompt Injection: Test API endpoints with structured payloads
 
•Shadow Models: Fingerprint inference endpoints
 
Safe Test: Deploy vulnerable SageMaker endpoint, validate detection.
 
Evidence & Reporting & Evidence Log Template
 
ID | Timestamp | Tool | Target | Finding | Confidence | Screenshot
R1 | 2026-04-24T08:00 | nmap | 192.168.56.101 | Apache 2.4.52 | High | [path]
W1 | 2026-04-24T08:15 | ZAP  | /admin | Exposed login | Medium | [path]
 
 
 
# Executive Summary Template
 
FINDINGS SUMMARY
High: 2    Medium: 3    Low: 5    Info: 12
 
# TOP PRIORITIES:
 
1. Exposed admin panel → WAF rule
2. Apache version → Patch
3. S3 public bucket → ACL fix
 
 
Purging & Verification Post-exercise mandatory:
 
# Purge
 
virsh destroy lab-vm*;
virsh undefine lab-vm*
rm -rf /lab_evidence/*
/tmp/lab_*
journalctl --vacuum-time=1h
 
# Verify
 
 
ps aux | grep -i lab  
# Empty
ss -tulpn  
# No lab listeners
find / -name "*lab*" 2>/dev/null  
# Empty
curl -I https://wkt12  # Production OK
 ---
 
# Sign off:
“Lab purged [timestamp] - Verified clean”
---
OSINT Workflow Integration Structured pivots:
 
Seed → Passive Sources → Validation → Pivot → Document
yourdomain.example
    ↓
Google dorks, Shodan, VirusTotal
    ↓
Multi-source confirmation
    ↓
New identifiers → Repeat
 
 
Pro Tip: Use Maltego or Spiderfoot for visual identifier mapping in labs.
---

 
 
