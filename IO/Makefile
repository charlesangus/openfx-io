TOP_SRCDIR = ..

PLUGINOBJECTS = ofxsThreadSuite.o tinythread.o \
ofxsFileOpen.o \
ofxsOGLTextRenderer.o \
ofxsOGLFontData.o \
ofxsRamp.o \
ofxsGenerator.o \
ofxsTransformInteract.o \
ofxsMultiPlane.o \
ofxsRectangleInteract.o \
ofxsLut.o \
GenericReader.o GenericWriter.o SequenceParsing.o \
SeExpr.o \
SeGrain.o \
SeNoise.o \
OCIOPluginBase.o GenericOCIO.o $(OCIO_OPENGL_OBJS) \
ReadEXR.o WriteEXR.o \
ReadFFmpeg.o FFmpegFile.o WriteFFmpeg.o PixelFormat.o \
ReadOIIO.o WriteOIIO.o \
OIIOGlobal.o \
OIIOText.o \
OIIOResize.o \
ReadPFM.o WritePFM.o \
ReadPNG.o WritePNG.o \
OCIOColorSpace.o \
OCIODisplay.o \
OCIOCDLTransform.o \
OCIOFileTransform.o \
OCIOLogConvert.o \
OCIOLookTransform.o \

OCIO_OPENGL_OBJS = GenericOCIOOpenGL.o glsl.o glad.o gladegl.o ofxsOGLUtilities.o

ifeq ($(OS),$(filter $(OS),Linux FreeBSD Darwin))
    PLUGINOBJECTS += RunScript.o
endif

PLUGINNAME = IO

# ls */*png */*svg|sed -e 's!^!../!' -e 's!$! \\!'|sort
RESOURCES = \
$(TOP_SRCDIR)/EXR/io.github.opennucleon.openfx.ReadEXR.png \
$(TOP_SRCDIR)/EXR/io.github.opennucleon.openfx.ReadEXR.svg \
$(TOP_SRCDIR)/EXR/io.github.opennucleon.openfx.WriteEXR.png \
$(TOP_SRCDIR)/EXR/io.github.opennucleon.openfx.WriteEXR.svg \
$(TOP_SRCDIR)/FFmpeg/io.github.opennucleon.openfx.ReadFFmpeg.png \
$(TOP_SRCDIR)/FFmpeg/io.github.opennucleon.openfx.ReadFFmpeg.svg \
$(TOP_SRCDIR)/FFmpeg/io.github.opennucleon.openfx.WriteFFmpeg.png \
$(TOP_SRCDIR)/FFmpeg/io.github.opennucleon.openfx.WriteFFmpeg.svg \
$(TOP_SRCDIR)/OCIO/io.github.opennucleon.openfx.OCIOCDLTransform.png \
$(TOP_SRCDIR)/OCIO/io.github.opennucleon.openfx.OCIOColorSpace.png \
$(TOP_SRCDIR)/OCIO/io.github.opennucleon.openfx.OCIODisplay.png \
$(TOP_SRCDIR)/OCIO/io.github.opennucleon.openfx.OCIOFileTransform.png \
$(TOP_SRCDIR)/OCIO/io.github.opennucleon.openfx.OCIOLogConvert.png \
$(TOP_SRCDIR)/OCIO/io.github.opennucleon.openfx.OCIOLookTransform.png \
$(TOP_SRCDIR)/OIIO/io.github.opennucleon.openfx.OIIOText.png \
$(TOP_SRCDIR)/OIIO/io.github.opennucleon.openfx.OIIOText.svg \
$(TOP_SRCDIR)/OIIO/io.github.opennucleon.openfx.ReadOIIO.png \
$(TOP_SRCDIR)/OIIO/io.github.opennucleon.openfx.ReadOIIO.svg \
$(TOP_SRCDIR)/OIIO/io.github.opennucleon.openfx.OIIOResize.png \
$(TOP_SRCDIR)/OIIO/io.github.opennucleon.openfx.OIIOResize.svg \
$(TOP_SRCDIR)/SeExpr/io.github.opennucleon.openfx.SeExpr.png \
$(TOP_SRCDIR)/SeExpr/io.github.opennucleon.openfx.SeExpr.svg \
$(TOP_SRCDIR)/OIIO/io.github.opennucleon.openfx.WriteOIIO.png \
$(TOP_SRCDIR)/OIIO/io.github.opennucleon.openfx.WriteOIIO.svg \
$(TOP_SRCDIR)/PFM/io.github.opennucleon.openfx.ReadPFM.png \
$(TOP_SRCDIR)/PFM/io.github.opennucleon.openfx.ReadPFM.svg \
$(TOP_SRCDIR)/PFM/io.github.opennucleon.openfx.WritePFM.png \
$(TOP_SRCDIR)/PFM/io.github.opennucleon.openfx.WritePFM.svg \
$(TOP_SRCDIR)/PNG/io.github.opennucleon.openfx.ReadPNG.png \
$(TOP_SRCDIR)/PNG/io.github.opennucleon.openfx.ReadPNG.svg \
$(TOP_SRCDIR)/PNG/io.github.opennucleon.openfx.WritePNG.png \
$(TOP_SRCDIR)/PNG/io.github.opennucleon.openfx.WritePNG.svg

ifeq ($(OS),$(filter $(OS),Linux FreeBSD Darwin))
RESOURCES += ../RunScript/io.github.opennucleon.openfx.RunScript.png \
             ../RunScript/io.github.opennucleon.openfx.RunScript.svg 
endif

VPATH += \
$(TOP_SRCDIR)/EXR \
$(TOP_SRCDIR)/FFmpeg \
$(TOP_SRCDIR)/OCIO \
$(TOP_SRCDIR)/OIIO \
$(TOP_SRCDIR)/PFM \
$(TOP_SRCDIR)/PNG \
$(TOP_SRCDIR)/SeExpr \
$(TOP_SRCDIR)/IOSupport/SequenceParsing

ifeq ($(OS),$(filter $(OS),Linux FreeBSD Darwin))
VPATH += $(TOP_SRCDIR)/RunScript
endif

include $(TOP_SRCDIR)/Makefile.master

CXXFLAGS += -I$(TOP_SRCDIR)/EXR -I$(TOP_SRCDIR)/FFmpeg -I$(TOP_SRCDIR)/OIIO -I$(TOP_SRCDIR)/PFM -I$(TOP_SRCDIR)/OCIO -I$(TOP_SRCDIR)/SeExpr -I$(TOP_SRCDIR)/PNG

ifeq ($(OS),$(filter $(OS),Linux FreeBSD Darwin))
CXXFLAGS += -I$(TOP_SRCDIR)/RunScript
endif

CXXFLAGS  += $(OCIO_CXXFLAGS) $(SEEXPR_CXXFLAGS) $(OPENEXR_CXXFLAGS) $(FFMPEG_CXXFLAGS) $(OIIO_CXXFLAGS) $(PNG_CXXFLAGS)
LINKFLAGS += $(OCIO_LINKFLAGS) $(SEEXPR_LINKFLAGS) $(OPENEXR_LINKFLAGS) $(FFMPEG_LINKFLAGS) $(OIIO_LINKFLAGS) $(PNG_LINKFLAGS)
