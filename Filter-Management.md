The Filter system allows you to block or replace activities. You can create filters that apply to specific activities or all activities at once.

**To access:** Settings (in popup) → **Manage Filters**

> [!NOTE]
> On this page, "activity" means the item Discord is showing, such as the song currently playing. When you select activities for a filter, you choose which website activities the filter applies to.

## Filter Types

### Block Filters

Prevent activities from being displayed. When an activity matches your filter criteria, it will be ignored.

### Replace Filters

Modify activity information before sending it to Discord. You can change the artist name, title, or both when an activity matches your criteria.

---

## Creating a Filter

### Step 1: Open the Filter Form

- Click the **"+ Add New Filter"** button.
- The form expands and shows all available options.

### Step 2: Choose Filter Mode

- **Block** - Prevents matching activities from being displayed
- **Replace** - Modifies activity information before sending it to Discord

### Step 3: Add Activity Entries

- Enter the **Artist** and/or **Title** you want to filter.
- Leave either field empty to match any value (wildcard).
- For Replace mode, specify the replacement artist/title.
- Click **"Add Entry"** to add multiple entries to the same filter.

**Quick Fill Option:** Click **"Fill with Current Activity"** to automatically populate the form with the currently playing activity.

### Step 4: Select Activities

- Choose which activities this filter applies to by toggling the switches.
- Enable **"Select All"** to apply the filter universally.
- When "All Activities" is enabled, individual activity selections are disabled.

### Step 5: Save the Filter

- Click **"Save"** to create your filter.
- Click **"Cancel"** to discard changes.

---

## Quick Block Current Activity

For faster blocking, use the **"Block Current Activity"** button at the top of the filter section:

- Instantly blocks the currently playing activity.
- The activity is automatically added to an existing block filter for that activity, or a new one is created if needed.
- There's no need to open the filter form.

---

## Filter Matching Rules

| Rule                  | Behavior                                       | Example                                                                      |
| --------------------- | ---------------------------------------------- | ---------------------------------------------------------------------------- |
| **Wildcard matching** | Leave artist or title empty to match any value | Empty artist = matches any artist                                            |
| **Case insensitive**  | Matching ignores case                          | "Artist Name" matches "artist name" and "ARTIST NAME"                        |
| **Exact matching**    | Filters match exact strings, not partial       | To block "Song (Remix)", you must specify the full title including "(Remix)" |
