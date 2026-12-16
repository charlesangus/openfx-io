PLUGINOBJECTS = ofxsThreadSuite.o tinythread.o \
	ReadOIIO.o WriteOIIO.o OIIOGlobal.o \
	OIIOText.o OIIOResize.o \
	GenericReader.o GenericWriter.o GenericOCIO.o SequenceParsing.o \
	ofxsOGLTextRenderer.o ofxsOGLFontData.o ofxsMultiPlane.o

PLUGINNAME = OIIO

RESOURCES = \
io.github.opennucleon.openfx.OIIOText.png \
io.github.opennucleon.openfx.OIIOText.svg \
io.github.opennucleon.openfx.ReadOIIO.png \
io.github.opennucleon.openfx.ReadOIIO.svg \
io.github.opennucleon.openfx.OIIOResize.png \
io.github.opennucleon.openfx.OIIOResize.svg \
io.github.opennucleon.openfx.WriteOIIO.png \
io.github.opennucleon.openfx.WriteOIIO.svg 

TOP_SRCDIR = ..
include $(TOP_SRCDIR)/Makefile.master

CXXFLAGS += $(OCIO_CXXFLAGS) $(OPENEXR_CXXFLAGS) $(OIIO_CXXFLAGS)
LINKFLAGS += $(OCIO_LINKFLAGS) $(OPENEXR_LINKFLAGS) $(OIIO_LINKFLAGS)
