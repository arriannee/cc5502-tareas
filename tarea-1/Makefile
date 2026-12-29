CPPFLAGS += -Iinclude
CXXFLAGS += -std=c++17
TESTS := punto_tests vector_tests poligono_tests
BINARIES := $(addprefix build/,$(TESTS))

.PHONY: all test run_all clean $(TESTS)
all: $(BINARIES)

$(TESTS): %: build/%

build/%: tests/%.cpp $(wildcard include/*.hpp) | build
	$(CXX) $(CPPFLAGS) $(CXXFLAGS) $< -o $@

build:
	mkdir -p $@

test run_all: all
	@set -e; for test in $(BINARIES); do ./$$test; done

clean:
	rm -rf build
