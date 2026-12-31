# Compliant GCS Bucket Module

This module enforces SC-12, SC-13, SC-28, AC-3, AU-11, and CM-6 on a Google Cloud Storage bucket. It creates a customer-managed encryption key with 90-day rotation, blocks public access, requires uniform access, sets a retention period, and applies required compliance labels. Production buckets must retain data for at least 365 days.
