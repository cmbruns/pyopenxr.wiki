# PyOpenXR Docstring Style Guide

This page establishes the docstring conventions for the `pyopenxr` codebase.

## General Guidelines

- All public-facing Python objects must include docstrings.
- Use Sphinx-compatible reStructuredText syntax.
- Favor clarity over verbosity.
- Include `:param:`, `:return:`, and `:raises:` where appropriate.
- Use `:class:` and `:func:` for rich linking.

## Docstring Examples

### Function

```python
def get_instance_proc_addr(instance: xr.Instance, name: str) -> xr.PFN_xrVoidFunction:
    """
    Retrieve a function pointer for an OpenXR core or extension function.

    This function wraps the native `xrGetInstanceProcAddr` call, allowing dynamic access
    to OpenXR API functions. It returns a raw function pointer that must be cast to the
    appropriate callable type before use.

    If `instance` is `None`, only a limited set of functions may be queried:
    - `xrEnumerateInstanceExtensionProperties`
    - `xrEnumerateApiLayerProperties`
    - `xrCreateInstance`

    For extension functions, the corresponding extension must have been enabled during
    instance creation via `enabled_extension_names`.

    :param instance: The OpenXR instance handle, or `None` for pre-instance functions.
    :type instance: xr.Instance
    :param name: The name of the function to query (e.g. `"xrCreateSession"`).
    :type name: str
    :return: A raw function pointer (`PFN_xrVoidFunction`) to the requested API function.
    :rtype: xr.PFN_xrVoidFunction
    :raises xr.FunctionUnsupportedError: If the function name is not recognized or not supported.
    :raises xr.HandleInvalidError: If the provided instance handle is invalid.
    :raises xr.InstanceLossPendingError: If the instance is in a loss-pending state.
    :raises xr.InitializationFailedError: If the runtime failed to initialize the query.
    :raises xr.RuntimeFailureError: For general runtime failure not covered by other error codes.
    :seealso: :class:`xr.PFN_xrVoidFunction`
    """
```

### Class

```python
class GraphicsRequirementsOpenGLKHR:
    """
    OpenGL graphics requirements provided by the XR_KHR_opengl_enable extension.

    :ivar min_api_version_supported: Minimum OpenGL version supported.
    :vartype min_api_version_supported: int
    :ivar max_api_version_supported: Maximum OpenGL version supported.
    :vartype max_api_version_supported: int
    """
```

### Module

```python
"""
xr.ext.KHR.opengl_enable

Bindings for XR_KHR_opengl_enable. Includes methods and constants for OpenGL support.

Functions:
- :func:`get_opengl_graphics_requirements`

Constants:
- :data:`NAME`
"""
```

### Constant or Variable

```python
NAME = "XR_KHR_opengl_enable"
"""The extension name string used during instance creation."""
```

### Decorator

```python
@xr.ensure_extension(NAME)
def get_something(...):
    """
    Ensures the required extension is enabled before proceeding.
    """
```

## Notes

- Use `.. code-block:: python` only when embedding examples inside docstrings.
- Prefer linking over repetition.
- Internal/private symbols don’t require full docstrings unless exposed during debugging.
