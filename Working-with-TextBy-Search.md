## Introduction

GPTextSearchRequest class is used for requesting the textby search info and GPTextSearchResponse is used for getting response.

## Example

```
GPTextSearchRequest *request = [[GPTextSearchRequest alloc] initWithQuery:@"restaurants in Sydney"];
    [request doFetchPlacesByTextSearch:^(GPTextSearchResponse *response, NSError *error) {
        if (!error) {
            if (response.status == GPRequestStatusOK) {
                self.results =[[NSMutableArray alloc] initWithArray:response.results];
            }
        }
    }];
```

You can use below additional parameters

### Parameters

```
@property (nonatomic,strong) NSString *query;
@property (nonatomic,assign) CLLocationCoordinate2D location;
@property (nonatomic,assign) NSInteger radius;
@property (nonatomic,assign) NSString *language;
@property (nonatomic,assign) NSInteger minprice;
@property (nonatomic,assign) NSInteger maxprice;
@property (nonatomic,assign) BOOL opennow;
@property (nonatomic,strong) NSArray *types;
@property (nonatomic,strong) NSString *pagetoken;
```
