This is Gannon jotting down how he got DynamoDB running locally

1.  Download the jar from https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.DownloadingAndRunning.html
2. Run it with `java -Djava.library.path=./DynamoDBLocal_lib -jar DynamoDBLocal.jar -sharedDb -port 8001` (it defaults to 8000)
  a. I have no idea what java version it needs, but I have 1.8
3. Download the AWS CLI https://aws.amazon.com/cli/
4. Run `aws configure` and enter anything to the fields (don't think they can be empty)
5. Test its working with `aws dynamodb list-tables --endpoint-url http://localhost:8001`
6. (Probably optional) download the NoSQL Workbench https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/workbench.settingup.html
  a. No idea if it'll be needed
7. Started just messing around with PynamoDB

Some references
- https://stackoverflow.com/questions/27329461/what-is-hash-and-range-primary-key
- https://stackoverflow.com/questions/55152296/how-to-model-one-to-one-one-to-many-and-many-to-many-relationships-in-dynamodb