PLUGINOBJECTS = \
	ReadFFmpeg.o FFmpegFile.o WriteFFmpeg.o PixelFormat.o \
	GenericReader.o GenericWriter.o GenericOCIO.o SequenceParsing.o ofxsMultiPlane.o
PLUGINNAME = FFmpeg

TOP_SRCDIR = ..
include $(TOP_SRCDIR)/Makefile.master

RESOURCES = \
io.github.opennucleon.openfx.ReadFFmpeg.png \
io.github.opennucleon.openfx.ReadFFmpeg.svg \
io.github.opennucleon.openfx.WriteFFmpeg.png \
io.github.opennucleon.openfx.WriteFFmpeg.svg 

CXXFLAGS += $(OCIO_CXXFLAGS) $(FFMPEG_CXXFLAGS)
LINKFLAGS += $(OCIO_LINKFLAGS) $(FFMPEG_LINKFLAGS)
