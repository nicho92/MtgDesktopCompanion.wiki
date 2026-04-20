# AnnouncesGUI User Guide

## Overview
`Announces module` is the desktop screen used to create, review, update, and delete marketplace announces.

The screen is split into two zones:
- **Top/Left:** the announces list (table).
- **Bottom/Right:** tabbed details for the selected announce.

<img width="1473" height="975" alt="image" src="https://github.com/user-attachments/assets/16b40bb6-1801-4ed1-8381-f802c3fd732d" />


---

## Main Toolbar
The toolbar at the top provides the main actions:

| Action | Purpose | Shortcut key |
|---|---|---|
| <img width="102" height="34" alt="image" src="https://github.com/user-attachments/assets/08e34484-1365-4e7c-8d21-0f83b8d35562" /> | Reload announces from the configured DAO source. | `U` |
| <img width="87" height="33" alt="image" src="https://github.com/user-attachments/assets/e31613ba-24c3-4451-a030-11d680c6a80c" /> | Create a new announce draft using the default webshop contact. | `N` |
| <img width="82" height="32" alt="image" src="https://github.com/user-attachments/assets/f15eac61-0188-4f97-9496-8e1b658c0af2" /> | Persist all modified announces (only rows marked as updated are saved). | `S` |
| <img width="91" height="34" alt="image" src="https://github.com/user-attachments/assets/9e2f4b3a-b55c-46ca-9c81-a4340280b950" /> | Delete the selected announce (with confirmation). | `D` |
| <img width="124" height="35" alt="image" src="https://github.com/user-attachments/assets/5e9abcc9-a883-47fe-b45e-413c03f1ba2d" /> | Extend end date of selected announces by **10 days** and reactivate if still valid. | `A` |

> Notes:
> - **Save** and **Delete** are enabled only when an announce is selected.
> - A busy indicator is shown while loading/saving in background workers.

---

## Announces Table
The table displays one row per announce with these columns:

1. `id`
2. `type`
3. `categorie`
4. `title`
5. `totalPrice`
6. `contact`
7. `startDate`
8. `endDate`
9. `status`

### Selection behavior
Selecting a row automatically populates the right-side tabs:
- **Details** tab with announce metadata.
- **Products** tab with announce stock items.
- **Contact** tab with seller/contact information.
- **GED** tab with attached files/images.

---

## Tabs

## 1) Details
Use this tab to edit the core announce data:
- Type (transaction direction)
- Title
- Description (HTML-capable editor)
- Start/End dates
- Total price
- Currency
- Category
- Reduction (%)
- Contact selector
- Condition
- Status

When you click **Save**, values from this form are written back to the current announce.

## 2) Products
Manage attached stock items:
- Add card items
- Add sealed products
- Remove selected products

<img width="1473" height="245" alt="image" src="https://github.com/user-attachments/assets/18e3e9c0-34d5-44ae-a0a6-27d7d371a7ee" />


If products are edited and you leave the tab without saving, a warning notification reminds you to save.

## 3) Contact
Shows editable contact identity and communication fields for the selected announce (name, address, email, phone, website, etc.), including email opt-in and active flags.

## 4) GED
Attach and manage announce media/documents:
- Drag-and-drop files
- Import from URL
- Import from webcam snapshots

<img width="709" height="198" alt="image" src="https://github.com/user-attachments/assets/f0ddc594-9c37-4510-b4ae-74f504cc4cac" />

---

## Typical Workflows

## Create a new announce
1. Click **New**.
2. Fill data in **Details**.
3. Add items in **Products**.
4. Optionally adjust **Contact** and add files in **GED**.
5. Click **Save**.

## Refresh announce expiration
1. Select one or more announces in the table.
2. Click **Update X days**.
3. Click **Save** to persist the new end dates.

## Remove an announce
1. Select the announce.
2. Click **Delete**.
3. Confirm deletion.

---

## Operational Notes
- Announces are loaded automatically when the tab is first shown.
- Long operations (load/save/media upload) run in background workers to keep the UI responsive.
- Save action persists only announces flagged as updated.

---

## Online website
- MTGCompanion embbed a web service to expose your announce online. Just launch the webtrader server : 
<img width="392" height="49" alt="image" src="https://github.com/user-attachments/assets/b866c52f-11e2-424c-89a3-079b355b23f3" />

<img width="974" height="822" alt="image" src="https://github.com/user-attachments/assets/dbfc577c-39ac-43a9-a618-ad2c4896c07b" />






