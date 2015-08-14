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
  loopback > UserModel.find({include:'storeConfigModels'}, cb)
  loopback > result[0]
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

4. Chaining based on `then` works too:

  ```
loopback > ReportModel.findById('...').then(function(result){console.log('hello',result)})
...
{ _bitField: 0,
  _fulfillmentHandler0: undefined,
  _rejectionHandler0: undefined,
  _progressHandler0: undefined,
  _promise0: undefined,
  _receiver0: undefined,
  _settledValue: undefined }
...
loopback > hello { name: '...',
  created: Thu Aug 13 2015 08:20:59 GMT-0500 (CDT),
  state: '...',
  supplier: { id: '...', name: '...' },
  ...
  id: ... }
  ```

5. Another example:

  ```
loopback > var allUsers = UserModel.find({include:'roles'},cb)
...
loopback > result[0]
{ realm: 'portal',
  username: 'admin@shoppinpal.com',
  password: '...',
  email: 'admin@shoppinpal.com',
  seedWithRole: 'admin',
  id: 1,
  roles: 
   [ { name: 'admin',
       created: Mon Jun 22 2015 17:11:54 GMT-0500 (CDT),
       modified: Mon Jun 22 2015 17:11:54 GMT-0500 (CDT),
       id: 1 } ] }
  ```

6. more ...

  ```
$ MONGOLAB_URI="mongodb://user:pwd@mongo.com/myDB" \
  NODE_ENV=dev \
  DEBUG=loopback:connector:* \
  loopback-console .
...
> StoreModel.find({where:{name:'41st Gift Shop'}},cb)

> StoreModel.find({where:{name: {like:'41st Gift Shop'} }},cb)

  loopback:connector:mongodb all +10s StoreModel { where: { name: { like: '41st Gift Shop' } } }
  loopback:connector:mongodb MongoDB: model=StoreModel command=find +0ms [ { name: { '$regex': /41st Gift Shop/ } }, [Function] ]

> StoreModel.find({where:{name: {like:'41st.Gift.Shop'} }},cb)
  loopback:connector:mongodb all +2m StoreModel { where: { name: { like: '41st.Gift.Shop' } } }
  loopback:connector:mongodb MongoDB: model=StoreModel command=find +1ms [ { name: { '$regex': /41st.Gift.Shop/ } }, [Function] ]

> StockOrderLineitemModel.count({"reportId":"55cc99bb3b52a6ebdeed394f"},cb)
# show me 3 docs
> StockOrderLineitemModel.find({"where":{"reportId":"55cc99bb3b52a6ebdeed394f"},"limit":3,"skip":0},cb)
# should match the 1st doc result
> StockOrderLineitemModel.find({"where":{"reportId":"55cc99bb3b52a6ebdeed394f"},"limit":1,"skip":0},cb)
# should match the 2nd doc result
> StockOrderLineitemModel.find({"where":{"reportId":"55cc99bb3b52a6ebdeed394f"},"limit":1,"skip":1},cb)
# should match the 3rd doc result
> StockOrderLineitemModel.find({"where":{"reportId":"55cc99bb3b52a6ebdeed394f"},"limit":1,"skip":2},cb)


> ReportModel.findById('55cc99bb3b52a6ebdeed394f',cb)
> ReportModel.findById('55cc99bb3b52a6ebdeed394f', {include: ['stockOrderLineitemModels']},cb)
> ReportModel.findById('55cc99bb3b52a6ebdeed394f', { include: {relation: 'stockOrderLineitemModels', scope: {skip:0,limit:5} } },cb)
> ReportModel.findById('55cc99bb3b52a6ebdeed394f', { include: {relation: 'stockOrderLineitemModels', scope: {skip:0,limit:5} } }).then(function(result){ console.log(result) })
  ```