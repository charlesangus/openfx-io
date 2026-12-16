PLUGINOBJECTS = ofxsThreadSuite.o tinythread.o \
ofxsGenerator.o ofxsRectangleInteract.o ofxsRamp.o ofxsTransformInteract.o \
ofxsOGLTextRenderer.o ofxsOGLFontData.o \
SeExpr.o SeNoise.o SeGrain.o \

PLUGINNAME = SeExpr
RESOURCES = io.github.opennucleon.openfx.SeExpr.png io.github.opennucleon.openfx.SeExpr.svg io.github.opennucleon.openfx.SeExprSimple.png io.github.opennucleon.openfx.SeExprSimple.svg

TOP_SRCDIR = ..
include $(TOP_SRCDIR)/Makefile.master

CXXFLAGS += $(SEEXPR_CXXFLAGS)
LINKFLAGS += $(SEEXPR_LINKFLAGS)
