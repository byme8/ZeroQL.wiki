Setup for netstandard is pretty much the same as for .net core accept you need additionaly to install json package and enable dontnet standard compatibility.

1. Then create netstandard2.1 library and add ZeroQL to it:
``` bash
# add tools manifest
dotnet new tool-manifest 
# add ZeroQL cli
dotnet tool install ZeroQL.Cli 
# create class library
dotnet new classlib -f netstandard2.1 -o QLClient 
# go to class library
cd QLClient
# add ZeroQL
dotnet add package ZeroQL 
# add json serializer
dotnet add package System.Text.Json
# pull schema
dotnet zeroql schema pull --url http://localhost:10000/graphql
# create ZeroQL config 
dotnet zeroql config init
# generate client
dotnet zeroql generate -c ./zeroql.json
```
3. Open `` QLClient.csproj `` in your IDE. You will see that it fails to compile because of errors in `` Generete/GraphQL.g.cs ``. Open `` csporj `` in editor and add line `` <LangVersion>latestmajor</LangVersion> `` in first `` PropertyGroup ``. Most errors should go away except one. The class `` ModuleInitializer `` is missing.
4. Open `` zeroql.json `` and add option `` "netstandardCompatibility": true ``. Regenerate client:
``` bash
dotnet zeroql generate -c ./zeroql.json
```
Now all compilation errors should go away and you are ready to use the ZeroQL. 
This setup has been tested for .Net Framework and Xamarin apps.