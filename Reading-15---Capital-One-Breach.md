- Occurred last year
- Hacker 'erratic' stole 1 million social insurance numbers and 140k SSNs
- Misconfigured AWS caused the breach
- What erratic did: logged into EC2 with SSH > found weak IAM role > assume said role > access desired bucket

Possible preventative measures:
- Don't allow IAM roles to be attached or replaced in production environment
- Clean unused roles and instances
- Review bucket permissions
- Administer an IDS or similar solutions