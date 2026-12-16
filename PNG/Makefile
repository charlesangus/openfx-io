PLUGINOBJECTS = \
	ReadPNG.o WritePNG.o \
	GenericReader.o GenericWriter.o GenericOCIO.o SequenceParsing.o ofxsMultiPlane.o ofxsFileOpen.o ofxsLut.o

PLUGINNAME = PNG

RESOURCES = \
io.github.opennucleon.openfx.ReadPNG.png \
io.github.opennucleon.openfx.ReadPNG.svg \
io.github.opennucleon.openfx.WritePNG.png \
io.github.opennucleon.openfx.WritePNG.svg

TOP_SRCDIR = ..
include $(TOP_SRCDIR)/Makefile.master

CXXFLAGS += $(OCIO_CXXFLAGS) $(PNG_CXXFLAGS)
LINKFLAGS += $(OCIO_LINKFLAGS) $(PNG_LINKFLAGS)
