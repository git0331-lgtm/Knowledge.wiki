```csharp
cd /tmp/ 
sudo -u postgres psql -c "CREATE USER replication WITH PASSWORD 'password' REPLICATION;"

※ パスワード指定
'password' → '12345'など