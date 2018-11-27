- [Cài đặt](https://techblog.vn/bai-2-cai-dat-mongodb-tren-windows)

- [Cấu hình](https://techblog.vn/bai-3-cau-hinh-va-chay-mongodb-tren-windows)

- Sử dụng 

 + chạy mongoDB :  chạy cmd : mongod --config "C:\mongoDB\config.txt" trong thư mục C:\mongoDB\bin (đường dẫn này là cấu hình ở trên)

 + Mở cmd khác gõ mongo

 + tạo DB : use NameDatabase

 + Kiểm tra Database đang sử dụng : db

 + xem tất cả các DB : show dbs (chỉ hiện DB đã có cấu trúc collection)

 + xóa DB : db.dropDatabase() (phải di chuyển vào DB cần xóa thì mới xóa dc)

 + tạo collection : db.createCollection(collectionName, option) 

   + collectionName là tên collection , option là các key (các tên cột trong sql) : 

        db.createCollection("admin",{
           validator:{
                       $or:[
                             {name: {$type:"string" }},
                             {password: {$type: "string"}},
                             {email: { $regex: "/@gmail\.com"}}
                           ]
                     }
           }
       )

 + xóa collection : db.collectionName.drop() : db.admin.drop()

 + xem list collection : show collections

 + Thêm dữ liệu : 

    +  insert : 

             db.admin.insert([
             {
                name: "Vu Thanh Tai",
                password: "admin",
                email: "thanhtai96nd@gmail.com"
             },
             {
                name: "administrator",
                password: "admin123",
                email: "thanhtaivtt@toidicode.com"
             }
             ])
    +  insertOne : chỉ thêm dc 1 dữ liệu và trả về ID dữ liệu vừa thêm

             db.admin.insertOne({
                name: "Vu Thanh Tai",
                password: "admin",
                email: "thanhtai96nd@gmail.com"
             })
    + inserMany : thêm dc nhiều dữ liệu và trả về ID dữ liệu vừa thêm

 + lấy dữ liệu :
 
     + db.collectionName.find() hoặc db.collectionName.find().pretty() (cái này hiển thị trên nhiều dòng)

     + lấy có điều kiện db.collection.find({điều kiện},{trường cần lấy}) => cái này là truy vấn như trong sql , điều kiện rỗng hay trường cần lấy rỗng thì đều chay dc 

       + bằng (=) : key: value . ví dụ : name : 'nguyen van a'

       + nhỏ hơn (<) : key: {$lt: value} . ví dụ age : {$lt:18}

       + nhỏ hơn bằng (<=) : key: {$lte: value} . ví dụ age : {$lte:18}

       + lớn hơn (>) : key: {$gt: value}

       + lớn hơn bằng (>=) : key: {$gte: value}

       + khác (!=) : key: {$ne: value}

       + thuộc (in) : key: {$in: [value1, value2,..]}

       + không thuộc (not in) : key: {$nin: [value1, value2,..]}

       + hoặc (or) : 
                  $or : [
                      {key1: value1},
                      {key2: value2},
                      ...,
                      {keyn: valuen}
                  ]

    + lấy ra giới han : db.collectionName.find().limit(number).pretty()

    + bỏ qua số lượng bản ghi : db.collectionName.find().skip(numberSkip).pretty()

    + sắp xếp : db.collectionName.find().sort({tên trường: kiểu sắp xếp}.pretty()

      + tăng : name: 1
      
      + giảm : age:-1

 + Sửa 

    + updateOne() : sửa 1 bản ghi đầu tiên nếu tìm thấy nhiều bản ghi như thế hoặc tạo mới nếu ko có với điều kiện upsert :true . filter là điều kiện update : {age: 18} . update là nội dung update : {$set: {name: "Toidicode"}}

             db.collectionName.updateOne(
               filter,
               update,
               {
                   upsert: <boolean>,
                   writeConcern: <document>
                   collation: <document>,
               }
             )

    + updateMany() : sửa dc nhiều bản ghi giống nhau còn đâu giống updateOne()

    + update() : multi: true thì là updateMany() , multi: false là updateOne()

           db.collection.update(
                filter,
                update,
                {
                   upsert: <boolean>,
                   multi: <boolean>,
                   writeConcern: <document>,
                   collation: <document>
                }
          )

  + Xóa : Query là điều kiện xóa.justOne:true thì chỉ xóa 1 bản ghi, justOne: false xóa các bản ghi thỏa mãn điều kiện.

       db.collectionName.remove(
         query,
         {
           justOne: <boolean>,
           writeConcern: <document>,
           collation: <document>
         }
      )

