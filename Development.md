# Python development

## Get version
```
import pyvmdk

pyvmdk.get_version()
```

## Open handle
```
import pyvmdk

vmdk_handle = pyvmdk.handle()

vmdk_handle.open("image.vmdk")

vmdk_handle.close()
```

**Note that the explicit call to close is not required.**

## Open handle using a file-like object
```
import pyvmdk

file_object = open("image.vmdk", "rb")

vmdk_handle = pyvmdk.handle()

vmdk_handle.open_file_object(file_object)

vmdk_handle.close()
```

**Note that the explicit call to close is not required.**

## Also see
```
import pyvmdk

help(pyvmdk)
help(pyvmdk.handle)
```

