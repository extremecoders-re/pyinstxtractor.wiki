## How to extract digitally signed exe's?

Pyinstxtractor will not work with digitally signed exe's as-is. You need to remove the signature first. There are several tools for this purpose:

* [Unsigntool](https://www.softpedia.com/get/System/System-Miscellaneous/Unsigntool.shtml)
* [RemoveSignCode](https://github.com/ng-pe/RemoveSignCode)
* [FileUnsigner](https://www.fluxbytes.com/software-releases/fileunsigner-v1-0/)
* [signtool](https://fleexlab.blogspot.com/2016/07/removing-digital-signatures-from-file.html)

## Do I need to fix the header of the extracted .pyc's?

You do not need to fix the header of the extracted pyc's. They are automatically taken care of. In case you are using an old version of pyinstxtractor from SourceForge please update to the latest version from here.





