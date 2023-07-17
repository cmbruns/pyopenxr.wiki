## pyopenxr API Level 1: ctypes API level

The lowest level pyopenxr API is the ctypes level.

* Function names exactly match the C language OpenXR API

```python
import xr
import xr.raw_functions as xrr

instance = xr.Instance()  # prepare output parameter
result = xrr.xrCreateInstance(
    xr.InstanceCreateInfo(
        enabled_extension_names=[xr.KHR_OPENGL_ENABLE_EXTENSION_NAME],
    ),
    instance
)
if result != xr.Result.SUCCESS:
    raise RuntimeError("call failed")

xrr.xrDestroyInstance(instance)  # Clean up
```

## Level 2: pythonic API

This is the recommended API.

There is a one-to-one correspondence between level 1 and level 2 functions.

* Functions are named using lower_case_separated_by_underscores.
* Functions are located in the xr module namespace, and thus have their initial "xr" prefix removed.
* Output parameters are generated as return values. Non-success return codes result in exceptions.
* The "two call" paradigm is automatically invoked for functions returning an array.

```python
import xr

instance = xr.create_instance(
    xr.InstanceCreateInfo(
        enabled_extension_names=[xr.KHR_OPENGL_ENABLE_EXTENSION_NAME],
    )
)

xr.destroy_instance(instance)  # Clean up
```

## Level 3: Object oriented API

* Context managers help clean up resources

