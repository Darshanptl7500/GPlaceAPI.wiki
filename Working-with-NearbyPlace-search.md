### Introduction

`GPPlaceSearchRequest` class is used for requesting the nearby search info and `GPPlaceSearchResponse` is used for getting response. 

## Example
```
 CLLocationCoordinate2D location =CLLocationCoordinate2DMake(37.76999, -122.44696);
    
    GPPlaceSearchRequest *request =[[GPPlaceSearchRequest alloc] initWithLocationCoordinate:location];
    request.radius = 500;
    request.rankby = GPRankByDistance;
    request.types = [NSArray arrayWithObjects:@"hospital",@"bank",@"atm", nil];
    [request doFetchPlaces:^(GPPlaceSearchResponse *response, NSError *error) {
      
        if (!error) {
            
            if (response.status == GPRequestStatusOK) {
                
                self.results =[[NSMutableArray alloc] initWithArray:response.results];
                
            }
        }
        
    }];
```

You can also use more additional parameters in `GPPlaceSearchRequest` class.
### Parameters
```
@property (nonatomic,assign)CLLocationCoordinate2D location;
@property (nonatomic,assign) NSInteger radius;
@property (nonatomic,assign) GPRankBy rankby;
@property (nonatomic,strong) NSString *keyword;
@property (nonatomic,assign) NSString *language;
@property (nonatomic,assign) NSInteger minprice;
@property (nonatomic,assign) NSInteger maxprice;
@property (nonatomic,strong) NSString *name;
@property (nonatomic,assign) BOOL opennow;
@property (nonatomic,strong) NSArray *types;
@property (nonatomic,strong) NSString *pagetoken;

```