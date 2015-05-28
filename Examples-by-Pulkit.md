1. Use a sample project to work with:

  ```
$ git clone https://github.com/ShoppinPal/warehouse sampleLoopbackProject
$ cd sampleLoopbackProject
$ npm install --save loopback-console
$ $(npm bin)/loopback-console .
============================================
...
  - Models: User, AccessToken, ACL, RoleMapping, Role, Application,
            UserModel, TeamModel, GlobalConfigModel, StoreConfigModel,
            StoreModel, ReportModel, StockOrderLineitemModel, SupplierModel
============================================
  ```
2. List all users

  ```
loopback > var allUsers = UserModel.find({})
loopback > allUsers._settledValue
[ {...},{...},{...}, ... {...} ]
loopback > allUsers._settledValue.length
20
  ```