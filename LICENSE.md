import re
from email import policy
from email.parser import BytesParser

# Load .eml file (saved email)
file_path = "sample_email.eml"

with open(file_path, "rb") as f:
    msg = BytesParser(policy=policy.default).parse(f)

# Print Subject
print("Subject:", msg["subject"])

# Print From
print("From:", msg["from"])

# Print To
print("To:", msg["to"])

# Print Date
print("Date:", msg["date"])

# Extract and print all URLs
print("\nLinks found in the email body:")
body = msg.get_body(preferencelist=('plain')).get_content()
urls = re.findall(r'(https?://\S+)', body)
for url in urls:
    print(url)
