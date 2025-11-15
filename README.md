# Vdraw
api for Vdraw.ai funny tools for social media site
# main
```cpp
#include "Vdraw.h"
#include <iostream>

int main() {
   Vdraw api;

    auto username = api.username_generate("username_idea").then([](json::value result) {
        std::cout << "Search results: " << result.serialize() << std::endl;
    });
    username.wait();
    
    return 0;
}
```

# Launch (your script)
```
g++ -std=c++11 -o main main.cpp -lcpprest -lssl -lcrypto -lpthread -lboost_system -lboost_chrono -lboost_thread
./main
```
