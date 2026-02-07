# Migration Guide (v4 to v5)

> **Note:** v5.0 is currently in development. This guide will be finalized when v5.0 is released.

## Why v5?

TP-Link deprecated their V1 cloud API and migrated to V2. The V1 API still works for some accounts but will likely be shut down eventually. v5 of this library uses the V2 API with:

- HMAC-SHA1 request signing
- Regional URL discovery
- MFA/2FA support
- Refresh token support
- New device types

## Breaking Changes

### 1. Default API Host Changed

```python
# v4 (old)
# Default: https://wap.tplinkcloud.com

# v5 (new)
# Default: https://n-wap.tplinkcloud.com
# Regional URL auto-discovered during login
```

If you were passing a custom `tplink_cloud_api_host`, you may need to update it.

### 2. Python Version Requirement

v5 requires **Python 3.10+** (v4 supported 3.9+).

### 3. New Dependencies

v5 adds no new external dependencies for signing (uses stdlib `hmac`, `hashlib`, `base64`). SSL CA chain is bundled as a package resource.

### 4. Login May Require MFA Callback

If your account has 2FA enabled:

```python
# v4 - would fail with error
device_manager = TPLinkDeviceManager(username, password)

# v5 - provide MFA callback
def mfa_handler(mfa_type, email):
    return input(f"Enter MFA code sent to {email}: ")

device_manager = TPLinkDeviceManager(
    username=username,
    password=password,
    mfa_callback=mfa_handler
)
```

### 5. New Exception Types

v5 introduces specific exception classes instead of generic `Exception`:

```python
# v4
try:
    device_manager = TPLinkDeviceManager(username, password)
except Exception as e:
    print(f"Login failed: {e}")

# v5
from tplinkcloud.exceptions import (
    TPLinkAuthError,
    TPLinkMFARequiredError,
    TPLinkTokenExpiredError
)

try:
    device_manager = TPLinkDeviceManager(username, password)
except TPLinkMFARequiredError as e:
    # Handle MFA
    pass
except TPLinkAuthError as e:
    # Handle auth failure
    pass
```

### 6. Refresh Token Support

v5 returns and stores refresh tokens. You can persist them for session resumption:

```python
# After login
token = device_manager.get_token()
refresh_token = device_manager.get_refresh_token()

# Later, resume session
device_manager = TPLinkDeviceManager()
device_manager.set_auth_token(token)
device_manager.set_refresh_token(refresh_token)
```

## What Stays the Same

- **Device control API** - `power_on()`, `power_off()`, `toggle()`, `get_sys_info()` all work the same
- **Device discovery** - `get_devices()`, `find_device()`, `find_devices()` unchanged
- **Schedule rules** - `TPLinkDeviceScheduleRuleBuilder` API unchanged
- **Energy monitoring** - `get_power_usage_realtime()` etc. unchanged
- **All existing device classes** - HS100, HS103, HS105, HS110, HS300, KP115, KP125, KP303, EP40

## New Features in v5

- MFA/2FA support
- Automatic token refresh
- New devices: HS200, KP200, KP400, KL420L5, KL430
- Custom exception classes
- Type hints throughout
