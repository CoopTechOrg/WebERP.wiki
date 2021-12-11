# Overview
Estimate Service

# Specification

## Definition of words
- "estimate cost" is probably cost. "概算" in Japanese.
- "quotation cost" is particular cost.
So this app use "estimate".

## Screen design
### Index page
We can loot at...
- Estimate no
- title
- customer name(`customers.name`)
- `created_at`
- `created_by`
- `is_passed` := Whether the estimate went through or not.
and so on.

### Create page
We can estimate template. This app also need a it :(

### Edit page
When `is_passed` is true, We can not push update button And only look estimate information.  
Only the person who created it can modify it.  
If the estimate has already been received, it can not be modified.  
This page can issue a quotation. But, not yet decided whether to send email.  