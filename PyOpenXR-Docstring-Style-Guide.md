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
def get_opengl_graphics_requirements(instance: xr.Instance, system_id: xr.SystemId) -> xr.GraphicsRequirementsOpenGLKHR:
    """
    Query OpenGL graphics requirements for a given system.

    Requires the `XR_KHR_opengl_enable` extension.

    :param instance: The OpenXR instance.
    :type instance: xr.Instance
    :param system_id: System identifier.
    :type system_id: xr.SystemId
    :return: OpenGL graphics requirements for the system.
    :rtype: xr.GraphicsRequirementsOpenGLKHR
    :raises xr.ResultException: On query failure or missing extension.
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
