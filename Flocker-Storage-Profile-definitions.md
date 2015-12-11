ClusterHQ has added a feature to provide volume level storage profiles.
We have now added support for these volume profiles as well and this is what volume configuration looks like for each of these profiles:  

1. GOLD  
   cached = true  
   dedupe = false  
   compression = false  
   residence = flash 

2. SILVER  
   cached = true  
   dedupe = true  
   compression = true  
   residence = HDD  
 
3. BRONZE  
   cached = false  
   dedupe = true  
   compression = true  
   residence = HDD 

By default, we enable GOLD profile for a volume