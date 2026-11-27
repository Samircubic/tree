CXXFLAGS ?= -std=c++17 -O0 -g -Wall -Wextra
CPPFLAGS += -Iheaders

.PHONY: all clean
all: tree

tree: sources/main.cpp headers/main.h
	$(CXX) $(CPPFLAGS) $(CXXFLAGS) $(LDFLAGS) sources/main.cpp $(LDLIBS) -o $@

clean:
	$(RM) tree
