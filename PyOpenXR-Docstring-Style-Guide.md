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
class Instance:
    """
    Opaque handle to an OpenXR instance object.

    An `xr.Instance` represents a connection between an OpenXR application and the
    OpenXR runtime. It encapsulates all runtime-managed state and serves as the root
    object for most OpenXR operations, including system queries, session creation,
    and extension dispatch.

    Instances are created via :func:`xr.create_instance`, and may be destroyed using
    :func:`xr.destroy_instance`. The runtime guarantees support for at least one
    instance per process, though multiple instances may be allowed depending on
    implementation.

    This object is opaque and cannot be directly inspected or modified. All interaction
    must occur through OpenXR API functions.

    :seealso: :func:`xr.create_instance`, :func:`xr.destroy_instance`, :class:`xr.InstanceCreateInfo`
    """
```

### Module

```python
"""
`xr` is the root module of pyopenxr, an unofficial Python binding for the OpenXR SDK.

It provides low-level access to the core OpenXR API for interacting with VR and AR runtimes,
including system queries, session management, and extension dispatch. This module wraps the
standard C interface in a Pythonic structure while preserving fidelity to the original spec.

For high-level utilities and ergonomic abstractions, see submodules and helper packages.
"""
```

```python
"""
Module xr.ext.KHR.opengl_enable — Python bindings for the XR_KHR_opengl_enable extension.

This module provides access to OpenGL-specific graphics requirements via OpenXR.
It exposes a Pythonic wrapper around `xrGetOpenGLGraphicsRequirementsKHR`, allowing
applications to query the minimum and maximum supported OpenGL versions for a given system.

To use this extension, ensure `"XR_KHR_opengl_enable"` is included in the list of
enabled extensions during instance creation.

:see: https://registry.khronos.org/OpenXR/specs/1.1/man/html/XR_KHR_opengl_enable.html
"""
```

### Constant or Variable

```python
NAME = "XR_KHR_opengl_enable"
"""The extension name string used during instance creation."""
```


## Notes

- Use `.. code-block:: python` only when embedding examples inside docstrings.
- Prefer linking over repetition.
- Internal/private symbols don’t require full docstrings unless exposed during debugging.
