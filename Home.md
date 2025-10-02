Data ingestion architecture with SSIS – How does AOS optimize the process of pulling data? Where are the main limits enforced – at the AOS level, FnO itself, or globally across the environment?

SSIS package errors – What are the most common root causes of failures in SSIS packages when integrating with FnO?

Pool warm-up – How exactly is the service pool initialized or "warmed up" during imports, and what factors influence the startup performance?

Import configuration optimization – Which configuration options, variables, and properties have the biggest impact on performance, and where should they be applied (SSIS side vs. FnO side)?

ImportFromPackageAsync rate limits – Are there specific throttling or rate-limiting considerations when using ImportFromPackageAsync? For large datasets, is it better to import one large file (e.g., ~1 GB) or split the data into smaller files with intervals between imports?

Staging performance – Why can the staging step take so long? What exactly happens under the hood during staging, and what row-level validations are performed that impact processing time?