# Duck.ai Code Collapser

Adds collapsible code snippets and an auto-collapse toggle to the Duck.ai chat interface to save screen space and improve readability.

## Features

- **Auto-Collapse Toggle**: A new setting in the Duck.ai **Settings** menu (under **Chats**) that automatically collapses all new code blocks as they are generated.
- **Manual Controls**: A chevron button added to the header of every code block for quick expanding and collapsing.
- **Dynamic Updates**: Works in real-time with streaming responses via a `MutationObserver`.
- **Persistent Settings**: Your preference is saved locally in your browser.

## Installation

1. Install a userscript manager such as **Tampermonkey** or **Violentmonkey**.
2. Install the `duckai-code-collapser.user.js` script from this repository.
3. (Optional) Install `duckai-tools.user.css` if you are using the shared DuckAI Tools theme.

**Match Pattern**: `https://duck.ai/*`

## Usage

1. Navigate to **Settings** $\rightarrow$ **Chats**.
2. Locate the **Auto-Collapse Code** toggle (found directly below "Chat History").
3. Toggle **On** to have all new code blocks start collapsed, or **Off** to keep them expanded by default.
4. Click the **chevron icon** in the top-right of any code block to manually toggle its visibility.

## Technical Details

- **Storage**: Uses `localStorage` under the key `duckai_auto_collapse` to persist the toggle state.
- **Mechanism**: The script clones the existing "Chat History" settings row to maintain a native look and feel, then modifies the DOM to hide code block children when the `.code-collapsed` class is present.
- **Privacy**: This script is entirely client-side. It does not collect or transmit any data.

## Limitations

- **Fragility**: Because Duck.ai uses obfuscated CSS class names, this script relies on specific selectors that may break if the site updates its layout.
- **Local Scope**: Settings are stored per browser profile and do not sync across different devices or browsers.
