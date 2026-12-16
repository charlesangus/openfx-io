PLUGINOBJECTS = \
	ReadEXR.o WriteEXR.o \
	GenericReader.o GenericWriter.o GenericOCIO.o SequenceParsing.o ofxsMultiPlane.o
PLUGINNAME = EXR
RESOURCES = io.github.opennucleon.openfx.WriteEXR.png \
io.github.opennucleon.openfx.WriteEXR.svg \
io.github.opennucleon.openfx.ReadEXR.png \
io.github.opennucleon.openfx.ReadEXR.svg 

TOP_SRCDIR = ..
include $(TOP_SRCDIR)/Makefile.master

CXXFLAGS += $(OCIO_CXXFLAGS) $(OPENEXR_CXXFLAGS)
LINKFLAGS += $(OCIO_LINKFLAGS) $(OPENEXR_LINKFLAGS)
