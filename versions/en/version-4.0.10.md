# Update notes

## Version 4.0.10 - May 2025

### Summary
This update brings functional fixes and several additions/improvements.

### New features
- **Right-click for actions**: Added the ability to right-click on a line to display actions (Text selection is handled)
- **Version display**: The version number is now displayed and a red dot appears when an update is available
- **Transaction history**: Added a filter in the "Badge type" column to filter by transaction types (Mobility operator badge, prepaid, credit card, etc...)

### Fixed bugs
- Stations: Terminal search did not work on offline terminals
- Accessing incident and transaction pages could generate an error
- Some pages could send multiple identical requests
- Terminal modal: Some buttons were missing and some buttons were clickable when conditions were not met
- Modal (List of presented badges): The date was not displayed
- Modal (List of presented badges): Missing translation for the title used to decipher status
- Transaction history: The export did not take into account the new "Badge type" filter
- Improved performance of card loading
- Transaction modification was not working correctly
- Some wallet prices are not displayed in the correct format (xx.xx €)
- Update/Create travel: Some markers are not clickable
- Addition of missing translations on certain pages

### Improvements
- Display of min and max wallet values on mobile and in the table
- Check for duplicate data on the terminal creation page
- Improved export of transactions