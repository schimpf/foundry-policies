# Inventory ZIP Password Strength Checker

> Check a password for an encrypted home inventory export. See the rating Home Inventory Claims gives it and what to change to reach the next level.

- Web: https://apps.schimpf.es/home-inventory-claims/zip-password-strength-checker/
- App: Kept: Home Inventory Insurance, https://apps.schimpf.es/home-inventory-claims/index.md
## How the rating is worked out

The app protects the encrypted ZIP export of your insurance claim inventory with a password you choose. It applies these rules:

- The password needs at least 10 characters and must be typed twice, identically. Anything shorter is rejected.
- Start at 1 point (weak).
- +1 if it uses at least 2 character types and at least 6 different characters.
- +1 if it uses at least 3 character types, or is 16 characters or longer.
- +1 if it uses at least 3 character types, is at least 14 characters long and has at least 10 different characters.

Character types are lowercase letters, uppercase letters, digits and symbols. The levels are weak (1), fair (2), good (3) and strong (4).

## Worked example

| Password | Length | Types | Different characters | Rating |
|---|---|---|---|---|
| kitchenbox | 10 | 1 | 10 | Weak |
| kitchen2024 | 11 | 2 | 10 | Fair |
| Maple#Tree2024 | 14 | 4 | 11 | Strong |

"kitchenbox" only earns the starting point. "kitchen2024" adds a point for two types and at least 6 different characters. "Maple#Tree2024" meets all three conditions.

## What the checker leaves out

- The rating counts length and character types. It does not check for common words or names, so a long phrase of dictionary words can still rate strong. A random passphrase is harder to guess.
- This page runs in your browser and sends nothing anywhere. Test a similar password instead of your real one.
- A lost password cannot be recovered. The app warns you at export. Write the password down and keep it apart from the file.
- The app also reminds you to copy the export off your device, and shares it through the system share sheet.

An interactive calculator is on the web page: https://apps.schimpf.es/home-inventory-claims/zip-password-strength-checker/
