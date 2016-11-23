1. setup.sh
```shell
libname=something
rm -rf ${CDIR}/${libname}
mkdir ${CDIR}/${libname}

touch ${CDIR}/${libname}/__init__.py
cp -rf ${PDIR}/install/bin/lib.py ${CDIR}/${libname}/
cp -rf ${PDIR}/install/lib/lib.so ${CDIR}/${libname}/

${python} ${CDIR}/setup.py bdist_egg
```

2. setup.py
```python
#!/usr/bin/env python

import os
from setuptools import setup

def read(fname):
    return open(os.path.join(os.path.dirname(__file__), fname)).read()

setup(
    name = "libname",
    version = "1.0.0",
    author = "someone",
    author_email = "someone@somewhere.com",
    description = ("......"),
    license = "BSD",
    keywords = "..., ...",
    url = "https://github.com/...",
    packages=['libname'],
    package_data={'libname': ['lib.so']},
    long_description=read('../README.md'),
    classifiers=[
        "Development Status :: 3 - Alpha",
        "Topic :: Utilities",
        'Programming Language :: Python :: 2.7',
        'Programming Language :: C',
    ],
)
```