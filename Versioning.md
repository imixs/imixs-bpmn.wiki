The Imixs-BPMN Project is managed by a maven parent project. The following section gives an overview how versioning is handled in this project. In general we are using "[Semantic Versioning](http://semver.org/)" from  [Tom Preston-Werner](http://tom.preston-werner.com/).

## The Release Number
The release Number is separated into three digits.

```
  2. 0. 1 
  |  |  |-- patch level
  |  |-------- minor version 
  |-------------- major version
```
### Major Version
The major version number indicates the general main release of Imixs-Workflow. This number did not change very often. Typical this number will be increase when a general redesign of the Imixs-Workflow-API is done or a fundamental new technology or framework is used like switching to Java 8. Often a new Major version implicates the need of a migration from older versions.
You can not mix artifacts or components with different major versions!

### Minor Version
The minor version number is used for new features or enhancements. For example adding a new controller or a service EJB can lead to an increase of the minor version number. As we use Maven as the general build and configuration framework, minor versions are typical reflected in dependencies. So for example the Imixs-Workflow-Engine depends on the Imixs-Workflow-Core API with the same minor version.
You should not mix artifacts or components with different major versions.

### Patch Level
The last digit is used for the Patch Level of a release. It indicates bug fixes made after a minor or major release. It is strongly recommended to always use the latest patch level version!
