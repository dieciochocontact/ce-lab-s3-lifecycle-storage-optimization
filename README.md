# Lab M7.07 - S3 Lifecycle Policies and Storage Optimization

## What I Did
- Created three S3 buckets simulating logs, analytics, and compliance data tiers
- Uploaded sample objects to each bucket (20 logs, 5 datasets, 3 archives)
- Analyzed storage usage and established a cost baseline
- Applied lifecycle policy to logs bucket: Standard → IA (30d) → Glacier (90d) → Delete (365d)
- Configured Intelligent-Tiering for the data bucket (analytics/ prefix)
- Enabled S3 Storage Lens for account-wide monitoring
- Documented projected cost savings

## Architecture

```mermaid
flowchart TD
    A[ce-lab-logs] -->|0-29d| B[Standard]
    B -->|30d| C[Standard-IA]
    C -->|90d| D[Glacier]
    D -->|365d| E[Deleted]

    F[ce-lab-data] -->|0-29d| G[Standard]
    G -->|30d| H[Intelligent-Tiering]

    I[ce-lab-archive] --> J[Standard - no policy applied]

    K[S3 Storage Lens] -.monitors.-> A
    K -.monitors.-> F
    K -.monitors.-> I
```

## Key Findings
- 28 objects across 3 buckets, ~32.45 MB total in this lab simulation
- Lifecycle policy on logs projected to save ~74% at enterprise scale (170 GB scenario)
- Intelligent-Tiering removes the need to predict access patterns for analytics data
- Storage Lens gives account-wide visibility once data populates (24-48h)

## Screenshots
- storage-lens-enabled.png