CPPFLAGS += -Iinclude
CXXFLAGS += -std=c++17
HEADERS := $(wildcard include/*.hpp)
HULL := src/gift_wrapping.cpp src/graham_scan.cpp
TESTS := punto_tests vector_tests poligono_tests convex_hull_test
SFML_LIBS := -lsfml-graphics -lsfml-window -lsfml-system

.PHONY: all test run_all run_convex_hull_test clean generar_puntos run_generar_puntos experimento run_experimento
all: $(addprefix build/,$(TESTS)) generar_puntos experimento

build:
	mkdir -p $@

build/%_tests: tests/%_tests.cpp $(HEADERS) | build
	$(CXX) $(CPPFLAGS) $(CXXFLAGS) $< -o $@

build/convex_hull_test: tests/convex_hull_test.cpp $(HULL) $(HEADERS) | build
	$(CXX) $(CPPFLAGS) $(CXXFLAGS) $(filter %.cpp,$^) -o $@

test run_all: $(addprefix build/,$(TESTS))
	@set -e; for t in $^; do ./$$t; done

run_convex_hull_test: build/convex_hull_test
	./$<

generar_puntos: build/generar_puntos
build/generar_puntos: src/generar_puntos.cpp | build
	$(CXX) $(CPPFLAGS) $(CXXFLAGS) $< -o $@

run_generar_puntos: build/generar_puntos
	cd build && ./generar_puntos

experimento: build/experimento
build/experimento: src/main.cpp $(HULL) $(HEADERS) | build
	$(CXX) $(CPPFLAGS) $(CXXFLAGS) $(filter %.cpp,$^) -o $@

run_experimento: build/experimento
	cd build && ./experimento

build/visualizar_%: visualizations/visualizacion_%.cpp $(HEADERS) | build
	$(CXX) $(CPPFLAGS) $(CXXFLAGS) $< $(LDFLAGS) $(SFML_LIBS) -o $@

build/puntos.txt: | build
	cp examples/puntos.txt $@

run_visualizacion_%: build/visualizar_% build/puntos.txt
	cd build && ./visualizar_$*

clean:
	rm -rf build
