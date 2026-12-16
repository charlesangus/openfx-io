PLUGINOBJECTS = \
	ReadPFM.o WritePFM.o \
	GenericReader.o GenericWriter.o GenericOCIO.o SequenceParsing.o ofxsMultiPlane.o ofxsFileOpen.o

PLUGINNAME = PFM

RESOURCES = \
io.github.opennucleon.openfx.ReadPFM.png \
io.github.opennucleon.openfx.ReadPFM.svg \
io.github.opennucleon.openfx.WritePFM.png \
io.github.opennucleon.openfx.WritePFM.svg  

TOP_SRCDIR = ..
include $(TOP_SRCDIR)/Makefile.master

CXXFLAGS += $(OCIO_CXXFLAGS)
LINKFLAGS += $(OCIO_LINKFLAGS)
