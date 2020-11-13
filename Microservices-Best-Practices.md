1. If you have configured hystrix for a method just invoke one endpoint if you have multiple like a) restcall b)db  then if anyone fails then 
fallback will be invoked, this is not good.