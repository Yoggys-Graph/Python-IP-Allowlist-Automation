# IP addresses that no longer have access to the restricted subnetwork
remove_list = ["192.168.97.225", "192.168.158.170", "192.168.201.40"]

# Read the current allow list
with open("allow_list.txt", "r") as file:
    ip_addresses = file.read()

# Convert the text into a list of IP addresses
ip_addresses = ip_addresses.split()

# Remove each revoked IP address if it is present
for element in ip_addresses[:]:
    if element in remove_list:
        ip_addresses.remove(element)

# Convert the updated list back into text, one IP per line
ip_addresses = "\n".join(ip_addresses)

# Write the updated allow list back to the file
with open("allow_list.txt", "w") as file:
    file.write(ip_addresses)

print("Allow list updated. Remaining IP addresses:")
print(ip_addresses)
