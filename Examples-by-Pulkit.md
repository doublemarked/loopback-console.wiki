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
3. Include one of the related models and check the value for a specific position in results array

  ```
  loopback > var related = UserModel.find({include:'storeConfigModels'})
  loopback > related._settledValue[0]
  {
    username: 'admin@shoppinpal.com',
    email: 'admin@shoppinpal.com',
    id: 1,
    storeConfigModels: [
      {
         name: 'xxx',
         currencyCode: 'USD',
         teamAdmin: [Object],
         objectId: 2
      }
    ]
  }
  ```
