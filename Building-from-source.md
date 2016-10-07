# Clone ZLog

```
git clone --recursive https://github.com/noahdesu/zlog.git
```

# Install Dependencies

You'll need the CMake build system, a C++ compiler that supports C++11, and a few other dependencies.

```bash
apt-get install cmake libboost-dev libboost-system-dev \
                libboost-program-options-dev protobuf-compiler \
                libprotobuf-dev
```

# Configure and Build

```bash
mkdir build
cd build
cmake ..
make -j3
```

# Run Development Backend Tests

```bash
./src/test/zlog-test-ram
```