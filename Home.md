mogodb不像mysql一样有固定的结构，所以在用聚合查询 $unwind的时候要注意，$unwind field时，如果field=null，会直接过略掉这条数据，如果不想过滤的话，需要配合使用preserveNullAndEmptyArrays: true，比如：
{
   $unwind: {
              path: "$orderItemLine.originalItemLineFromEDIs",
              preserveNullAndEmptyArrays: true
            }
}