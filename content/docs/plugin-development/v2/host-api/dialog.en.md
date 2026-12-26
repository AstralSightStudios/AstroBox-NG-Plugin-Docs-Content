---
title: Dialog Interface
---

Displays dialogs in the host UI, picks local files, starts file-saving sessions, and opens external URLs.

## Interface Definition

```wit
interface dialog {
    enum dialog-type {
        ALERT,
        INPUT
    }

    enum dialog-style {
        WEBSITE,
        SYSTEM
    }

    record dialog-button {
        id: string,
        primary: bool,
        content: string
    }

    record dialog-info {
        title: string,
        content: string,
        buttons: list<dialog-button>
    }

    record dialog-result {
        clicked-btn-id: string,
        input-result: string
    }

    record pick-config {
        read: bool,
        copy-to: option<string>,
    }

    record filter-config {
        multiple: bool,
        extensions: list<string>,
        default-directory: string,
        default-file-name: string,
    }

    record pick-result {
        name: string,
        data: list<u8>,
    }

    record save-session {
        session-id: u64,
        name: string,
    }

    show-dialog: func(dialog-type: dialog-type, style: dialog-style, info: dialog-info) -> future<dialog-result>;

    pick-file: func(config: pick-config, filter: filter-config) -> future<pick-result>;

    save-file-start: func(filter: filter-config) -> future<result<save-session>>;
    save-file-write-chunk: func(session-id: u64, data: list<u8>) -> future<result>;
    save-file-finish: func(session-id: u64) -> future<result>;
    save-file-abort: func(session-id: u64) -> future;

    open-url: func(url: string);
}
```

## Types

### dialog-type

- `ALERT`: Alert/confirmation dialog.
- `INPUT`: Dialog with a text input field.

### dialog-style

- `WEBSITE`: Web-styled modal dialog.
- `SYSTEM`: Native system dialog.

### dialog-button

- `id`: Button identifier, returned in `dialog-result.clicked-btn-id` when clicked.
- `primary`: Whether this is the primary button.
- `content`: Button label text.

### dialog-info

- `title`: Dialog title.
- `content`: Dialog body text.
- `buttons`: List of buttons.

### dialog-result

- `clicked-btn-id`: ID of the button clicked by the user.
- `input-result`: Text entered in the input field. Only used for `INPUT` dialogs.

### pick-config

- `read`: Whether the host should read the file contents and return them in `pick-result.data`.
- `copy-to`: Optional destination path to copy the file to. Supports relative paths within the installation directory. When [storage directories](./storage) are enabled, paths under `/data` or `/cache` are also supported, such as `/data/covers/current.png`.

### filter-config

- `multiple`: Whether multiple selection is allowed.
- `extensions`: File extension filter.
- `default-directory`: Default directory to open.
- `default-file-name`: Default file name.

### pick-result

- `name`: File name.
- `data`: File contents as bytes. Only returned when `pick-config.read = true`.

### save-session

- `session-id`: Save session ID.
- `name`: Final file name selected by the host.

## Functions

### show-dialog

- Parameters:
  - `dialog-type: dialog-type`
  - `style: dialog-style`
  - `info: dialog-info`
- Returns: `future<dialog-result>`.

### pick-file

- Parameters:
  - `config: pick-config`
  - `filter: filter-config`
- Returns: `future<pick-result>`.

### save-file-start

- Parameters: `filter: filter-config`
- Returns: `future<result<save-session>>`.
- Description: Returns a save session on success, or `Err(())` on failure or user cancellation.

### save-file-write-chunk

- Parameters:
  - `session-id: u64`
  - `data: list<u8>`
- Returns: `future<result>`.

### save-file-finish

- Parameters: `session-id: u64`
- Returns: `future<result>`.

### save-file-abort

- Parameters: `session-id: u64`
- Returns: `future<()>`.

### open-url

- Parameters: `url: string`
- Returns: `()`.
- Description: Synchronous interface that typically opens the URL using the host's default system browser.

## Current Behavior

- In `show-dialog`, `ALERT + SYSTEM` uses a native system dialog.
- In `show-dialog`, `WEBSITE` style supports both `ALERT` and `INPUT`.
- `INPUT + SYSTEM` currently has no host implementation and usually returns a default empty result.
- System dialogs support at most 3 buttons; extra buttons are truncated by the host.
- System dialogs prioritize buttons with `primary = true` first before mapping them to the system button order.
- Although `filter-config.multiple` exists in `pick-file`, the current WIT return type only holds a single `pick-result`; if multiple files are selected, the host currently returns only the first one.
- When the user cancels `pick-file`, it does not return `Err`, but instead returns an empty `pick-result`: `name = ""` and `data = []`.
- If `copy-to` is set while `read = false`, the host still reads the file contents to complete the copy, without returning the bytes to the plugin.
- When `copy-to` points to a directory, the original file name is preserved; for example, copying `cover.png` to `/data/covers` results in `/data/covers/cover.png`. Using `..` or absolute paths outside the mounted directories is not allowed.
- `save-file-*` forms a chunked save pipeline: `save-file-start -> save-file-write-chunk -> save-file-finish`. To cancel partway through, call `save-file-abort`.
- `save-file-start` returns `Err(())` when the user cancels, unlike `pick-file`.
- Save sessions are isolated by `(plugin-name, session-id)` and are not shared across different plugins.
- `open-url` is fire-and-forget; if the host fails to open the browser, no error is returned to the plugin.

## Examples

```rust tab="Rust"
use crate::astrobox::psys_host::dialog::{
    self, DialogButton, DialogInfo, DialogStyle, DialogType, FilterConfig,
};

const CONFIRM_ID: &str = "confirm";
const CANCEL_ID: &str = "cancel";

pub async fn prompt_name() -> Option<String> {
    let ret = dialog::show_dialog(
        DialogType::Input,
        DialogStyle::Website,
        &DialogInfo {
            title: "Enter Name".into(),
            content: "Please enter a new configuration name".into(),
            buttons: vec![
                DialogButton {
                    id: CONFIRM_ID.into(),
                    primary: true,
                    content: "Confirm".into(),
                },
                DialogButton {
                    id: CANCEL_ID.into(),
                    primary: false,
                    content: "Cancel".into(),
                },
            ],
        },
    )
    .await;

    if ret.clicked_btn_id != CONFIRM_ID {
        return None;
    }

    let value = ret.input_result.trim().to_string();
    if value.is_empty() {
        None
    } else {
        Some(value)
    }
}

pub async fn export_text(default_file_name: &str, text: &str) -> Result<(), ()> {
    let session = dialog::save_file_start(&FilterConfig {
        multiple: false,
        extensions: vec!["txt".into()],
        default_directory: "".into(),
        default_file_name: default_file_name.into(),
    })
    .await?;

    dialog::save_file_write_chunk(session.session_id, text.as_bytes()).await?;
    dialog::save_file_finish(session.session_id).await
}
```

```go tab="Go"
package plugin

import (
	dialog "astroboxplugin/bindings/astrobox_psys_host_dialog"
	"fmt"
	"strings"

	"github.com/bytecodealliance/wit-bindgen/wit_types"
)

const (
	dialogConfirmID = "confirm"
	dialogCancelID  = "cancel"
)

func confirmDialog(title string, content string) bool {
	ret := dialog.ShowDialog(
		dialog.DialogTypeAlert,
		dialog.DialogStyleSystem,
		dialog.DialogInfo{
			Title:   title,
			Content: content,
			Buttons: []dialog.DialogButton{
				{Id: dialogConfirmID, Primary: true, Content: "Confirm"},
				{Id: dialogCancelID, Primary: false, Content: "Cancel"},
			},
		},
	).Read()
	return ret.ClickedBtnId == dialogConfirmID
}

func pickLocalFile() (string, []byte, error) {
	ret := dialog.PickFile(
		dialog.PickConfig{Read: true, CopyTo: wit_types.None[string]()},
		dialog.FilterConfig{
			Multiple:         false,
			Extensions:       []string{"json", "txt"},
			DefaultDirectory: "",
			DefaultFileName:  "",
		},
	).Read()
	if strings.TrimSpace(ret.Name) == "" {
		return "", nil, fmt.Errorf("no file selected")
	}
	return ret.Name, ret.Data, nil
}

func saveText(defaultFileName string, content string) error {
	ret := dialog.SaveFileStart(
		dialog.FilterConfig{
			Multiple:         false,
			Extensions:       []string{"txt"},
			DefaultDirectory: "",
			DefaultFileName:  defaultFileName,
		},
	).Read()
	if ret.IsErr() {
		return fmt.Errorf("no save location selected")
	}

	session := ret.Ok()
	writeRet := dialog.SaveFileWriteChunk(session.SessionId, []byte(content)).Read()
	if writeRet.IsErr() {
		dialog.SaveFileAbort(session.SessionId).Read()
		return fmt.Errorf("failed to write local chunk")
	}

	finishRet := dialog.SaveFileFinish(session.SessionId).Read()
	if finishRet.IsErr() {
		return fmt.Errorf("failed to finish local save")
	}
	return nil
}
```
