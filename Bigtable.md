### install cbt
```
go get -u cloud.google.com/go/bigtable/cmd/cbt
```

### create ~/.cbtrc
```
project = [project id]
instalce = [bigtable instance id]
```

### operate bigtable
```
cbt createtable test-table
cbt ls
cbt createfamily test-table testcf
cbt set test-table r1 testcf:column1=test-value
cbt read test-table
cbt deletetable test-table
```
* cbt readコマンドに指定できるのはrowのprefix、start、end、countくらいで複雑なクエリは投げられない。
* 複雑なデータ処理を行うためにはAPIを使うかCloudDataprocを利用することになる。