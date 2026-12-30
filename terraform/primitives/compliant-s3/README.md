# Compliant S3 Primitive

This module enforces SC-28, AU-3, AU-6, CM-6, AC-3 on a single S3 bucket. The primary bucket uses AES-256 encryption, versioning, a full public access block, and required compliance tags. Its access logs go to a separate log bucket, which is also encrypted and blocked from public access.
