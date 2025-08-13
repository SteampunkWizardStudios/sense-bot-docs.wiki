# Claiming
1. Ensure you are boosting one of the [configured servers](https://github.com/SteampunkWizardStudios/sense-bot-docs/wiki/Booster-Role-Config).
2. Run `/role edit` to create a role edit menu
<img width="463.5" alt="image" src="https://github.com/user-attachments/assets/368ec0c9-7919-4c87-9415-49a29055d07e" />

3. Run `/role claim` to claim the role
<img width="711.75" alt="image" src="https://github.com/user-attachments/assets/6322e8a2-9c8a-4859-a04a-db48e4ad3c89" />


# Editing

1. Run `/role edit` to bring up your role edit menu if you do not have it up already.

<img width="666" alt="image" src="https://github.com/user-attachments/assets/d7d57f9c-92ed-428f-9508-5779f3eb4025" />

2. Press one of the commands shown (`/role name`, `/role color-solid`, etc.) and fill out the option(s).

<img width="490" alt="image" src="https://github.com/user-attachments/assets/68e842aa-2386-465f-b753-cafecb71bdc8" />

3. Review the changes

<img width="684" alt="image" src="https://github.com/user-attachments/assets/d76d7f88-aa03-4e8f-b5ee-512635befdc8" />

4. For options that require approval (name and icon) press "Submit" when you're done editing.

<img width="662.25" alt="image" src="https://github.com/user-attachments/assets/cc7aaa66-29bc-44bb-91a1-c3702a0a647f" />

5. Wait for [approval](https://github.com/SteampunkWizardStudios/sense-bot-docs/wiki/Role-Edit-Approval-Process), if your DMs are open, you will receive a notification when it is approved or denied.

# Edit Options
## Name
The name of the role, when created uses the name "(displayName)'s role"

## Color
Does not require approval.

> [!IMPORTANT]
> You must be boosting a server that grants access to enhanced role styles to use the gradient or holographic options.

The color inputs (`color`, `start` or `end`) accept multiple formats:
- A hexadecimal color (#ff0000)
- A hexadecimal color without the # sign (ff0000)
- A hexadecimal integer (0xff0000)
- "Random"
- A preset Discord color name ("White", "Aqua", "Blurple", "NotQuiteBlack", etc.)

> [!NOTE]
> A pure black color is the default color for Discord roles and will remove the color rather than making it black.

<details>
<summary>Full List of Preset Colors</summary>

- Default

- White

- Aqua

- Green

- Blue

- Yellow

- Purple

- LuminousVividPink

- Fuchsia

- Gold

- Orange

- Red

- Grey

- Navy

- DarkAqua

- DarkGreen

- DarkBlue

- DarkPurple

- DarkVividPink

- DarkGold

- DarkOrange

- DarkRed

- DarkGrey

- DarkerGrey

- LightGrey

- DarkNavy

- Blurple

- Greyple

- DarkButNotBlack

- NotQuiteBlack 

</details>

## Icon
> [!IMPORTANT]
> Icons must be a PNG, JPG or WEBP image less than 2MB

Can be uploaded or set to a previously uploaded icon.

Uploaded icons are stored in the `/uploads/icons` directory with a subdirectory for each user id. Inside the user directories are the uploaded icons, whose names populate the autocomplete for `/role icon-previous`. Icons are never deleted automatically.

Use `/role icon-remove` to remove your role's icon.

## Edit Menu Buttons
<img width="480" alt="image" src="https://github.com/user-attachments/assets/469333be-7f55-4a53-ae9f-c730bfa472de" />


"Submit" sends a request to make the drafted changes.

"Clear Changes" clears your drafted changes.

"Feedback" links to the feedback/support thread.

# Deleting
`/role delete`
