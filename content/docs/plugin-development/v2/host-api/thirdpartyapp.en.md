---
title: ThirdpartyApp Interface
---

Manages and launches third-party quick apps on wearable devices.

## Interface Definition

```wit
interface thirdpartyapp {
    record app-info {
        package-name: string,
        fingerprint: list<u32>,
        version-code: u32,
        can-remove: bool,
        app-name: string
    }

    launch-qa: func(addr: string, app-info: app-info, page-name: string) -> future<result>;
    get-thirdparty-app-list: func(addr: string) -> future<result<list<app-info>>>;
}
```

## Types

### app-info

- `package-name`: Package name.
- `fingerprint`: Signature fingerprint.
- `version-code`: Version code.
- `can-remove`: Whether uninstallation is allowed.
- `app-name`: App name.

## Functions

### launch-qa

- Parameters:
  - `addr: string` Device address.
  - `app-info: app-info` Target app information.
  - `page-name: string` Target page.
- Returns: `future<result>`.

### get-thirdparty-app-list

- Parameters: `addr: string` Device address.
- Returns: `future<result<list<app-info>>>`.
- Description: Returns the app list on success, or `Err(())` on failure.

## Permissions

- Both interfaces trigger a `thirdpartyapp` permission check.
- If the plugin has not declared `thirdpartyapp`, or if the user denies permission, `Err(())` is returned.

## Notes

- `get-thirdparty-app-list` actively requests the quick app list through the device's `ResourceSystem` and waits for the device's response.
- If the device does not exist, `ResourceSystem` is unavailable, or the device does not respond as expected, `Err(())` is returned.
- `launch-qa` prefers the `app-info` you pass in; if `package-name` is non-empty while `fingerprint` is empty, the host attempts to fill in the signature info by matching the package name against apps currently installed on the device.
- If `package-name` is empty or the matching app cannot be found on the target device, `launch-qa` returns `Err(())`.

## Examples

```rust tab="Rust"
use crate::astrobox::psys_host;

pub async fn launch_first_app(addr: &str) -> Result<(), ()> {
    let ret = psys_host::thirdpartyapp::get_thirdparty_app_list(addr).await;
    let apps = ret?;
    let Some(app) = apps.into_iter().next() else {
        return Ok(());
    };

    psys_host::thirdpartyapp::launch_qa(addr, &app, "pages/index").await
}
```

```go tab="Go"
package plugin

import (
	"errors"
	thirdpartyapp "astroboxplugin/bindings/astrobox_psys_host_thirdpartyapp"
)

func launchFirstApp(addr string) error {
	ret := thirdpartyapp.GetThirdpartyAppList(addr).Read()
	if ret.IsErr() {
		return errors.New("get-thirdparty-app-list failed")
	}

	apps := ret.Ok()
	if len(apps) == 0 {
		return nil
	}

	launchRet := thirdpartyapp.LaunchQa(addr, apps[0], "pages/index").Read()
	if launchRet.IsErr() {
		return errors.New("launch-qa failed")
	}
	return nil
}
```
