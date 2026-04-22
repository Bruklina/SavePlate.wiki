# DonationListing
This concept represents a specific batch of surplus food offered by a business for donation.

### Attributes:
* **foodDescription:** A text summary of what the food is.
* **quantity:** The weight or count of the items.
* **expiryDate:** The date and time after which the food is no longer safe to eat.
* **status:** Current state (Available, Claimed, Completed, Expired, Urgent).

### Domain Model Fragment:
![DonationListing Diagram]<img width="1296" height="584" alt="image" src="https://github.com/user-attachments/assets/c7940c11-393f-4440-9f8d-cd8d2fca365c" />

# SafetyInformation
Crucial data attached to every donation to ensure health regulation compliance and safe handling during transport and storage.

### Attributes:
* **storageInstructions:** Required temperature or environment (e.g., "Keep Refrigerated").
* **allergenList:** Disclosure of common allergens (e.g., "Contains Nuts", "Gluten-Free").
* **handlingNotes:** Any specific physical handling requirements (e.g., "Fragile").

### Relationships:
* Part of a **DonationListing**.
### Related concepts from the domain model

# Food Bank Coordinator
This concept represents the primary user at a receiving organization (food bank or community pantry) responsible for managing incoming donations and system settings.

### Attributes:
* **organization name:** The official name of the charity or food bank.
* **storage capacity:** A description of available storage (e.g., "Walk-in freezer", "Dry storage only") used to determine if they can accept specific donations.

### Domain Model Fragment:
*(You can paste an image link here later showing just the Food Bank Coordinator box from your diagram)*