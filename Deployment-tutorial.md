1. Compile `cis1-webui-native-srv-cpp` with `cmake . -DCMAKE_BUILD_TYPE=Release && make`
2. Copy `ts_ws` executable and `example_config.ini` to desired folder
2. Edit config
3. Copy static files to `doc_root` directory from config
4. Run `./ts_ws ${config_path}`
5. Make admin user in CLI

Add new user from interface currently impossible. But you can add it directly to database.