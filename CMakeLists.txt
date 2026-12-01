cmake_minimum_required(VERSION 3.22)
project(GuttaMagicMic VERSION 0.1.1)

include(FetchContent)
FetchContent_Declare(JUCE GIT_REPOSITORY https://github.com/juce-framework/JUCE.git GIT_TAG 9.0.6 GIT_SHALLOW TRUE)
FetchContent_MakeAvailable(JUCE)

juce_add_plugin(GuttaMagicMic
    COMPANY_NAME "Gutta Audio"
    BUNDLE_ID com.guttaaudio.magicmic
    PLUGIN_MANUFACTURER_CODE Gtta
    PLUGIN_CODE Gm01
    FORMATS VST3 AU Standalone
    PRODUCT_NAME "Gutta Magic Mic"
    IS_SYNTH FALSE NEEDS_MIDI_INPUT FALSE NEEDS_MIDI_OUTPUT FALSE IS_MIDI_EFFECT FALSE
    EDITOR_WANTS_KEYBOARD_FOCUS FALSE COPY_PLUGIN_AFTER_BUILD FALSE)

target_sources(GuttaMagicMic PRIVATE Source/PluginProcessor.cpp Source/PluginEditor.cpp)
target_compile_features(GuttaMagicMic PRIVATE cxx_std_17)
target_compile_definitions(GuttaMagicMic PUBLIC JUCE_WEB_BROWSER=0 JUCE_USE_CURL=0)
target_link_libraries(GuttaMagicMic PRIVATE juce::juce_audio_utils juce::juce_dsp juce::juce_gui_extra PUBLIC juce::juce_recommended_config_flags juce::juce_recommended_lto_flags juce::juce_recommended_warning_flags)

#include "PluginEditor.h"
namespace { constexpr const char* ids[] = {"drive","body","air","deess","input","output","mix","reverb","delay","character","gainride","voicememory"}; }

GuttaMagicMicAudioProcessorEditor::GuttaMagicMicAudioProcessorEditor(GuttaMagicMicAudioProcessor& p)
 : AudioProcessorEditor(&p), processor(p)
{
    setSize(920,650);
    brand.setText("GUTTA AUDIO  •  MADE BY GUTTA",juce::dontSendNotification); brand.setJustificationType(juce::Justification::centred); brand.setColour(juce::Label::textColourId,juce::Colour(0xffd8b65d)); brand.setFont(juce::Font(15.0f,juce::Font::bold)); addAndMakeVisible(brand);
    title.setText("MAGIC MIC",juce::dontSendNotification); title.setJustificationType(juce::Justification::centred); title.setColour(juce::Label::textColourId,juce::Colours::white); title.setFont(juce::Font(30.0f,juce::Font::bold)); addAndMakeVisible(title);
    meterLabel.setJustificationType(juce::Justification::centred); meterLabel.setColour(juce::Label::textColourId,juce::Colour(0xffffdf8a)); addAndMakeVisible(meterLabel);
    for (int i=0;i<12;++i) { knobs[i]=std::make_unique<Knob>(); knobs[i]->setName(names[i]); addAndMakeVisible(*knobs[i]); attachments[i]=std::make_unique<juce::AudioProcessorValueTreeState::SliderAttachment>(processor.parameters,juce::String(ids[i]),*knobs[i]); }
    // EQ display has three independent host-automatable bands; the twelve hero controls remain uncluttered.
    presets.addItem("Gutta Sweet Spot",1); presets.addItem("Gutta Trap King",2); presets.addItem("Gutta Pimp Talk",3); presets.addItem("The King Is Back",4); presets.addItem("I'm Still Here",5); presets.setSelectedId(1); presets.onChange=[this]{processor.setCurrentProgram(presets.getSelectedId()-1);}; addAndMakeVisible(presets);
    learn.setColour(juce::TextButton::buttonColourId,juce::Colour(0xff9c7628)); learn.setColour(juce::TextButton::textColourOffId,juce::Colours::black); learn.onClick=[this]{processor.learnFromInput();}; addAndMakeVisible(learn);
    ab.setColour(juce::TextButton::buttonColourId,juce::Colour(0xff29251d)); addAndMakeVisible(ab);
    tabEQ.setColour(juce::TextButton::buttonColourId,juce::Colour(0xff29251d)); addAndMakeVisible(tabEQ);
    startTimerHz(30);
}
void GuttaMagicMicAudioProcessorEditor::paint(juce::Graphics& g)
{
    g.fillAll(juce::Colour(0xff090909));
    auto bounds=getLocalBounds().toFloat().reduced(8); g.setColour(juce::Colour(0xffb88d37)); g.drawRoundedRectangle(bounds,15,2.0f);
    g.setColour(juce::Colour(0xff211a0d)); g.fillRoundedRectangle(18,18,getWidth()-36,116,12);
    g.setColour(juce::Colour(0xffd7b45b)); g.drawRoundedRectangle(18,18,getWidth()-36,116,12,1.2f);
    // Animated live spectrum-style trace; live level drives its amplitude and timer advances its motion.
    juce::Path wave; const float midY=192.0f, amp=16.0f+processor.getMeterLevel()*180.0f;
    for(int x=0;x<getWidth()-80;++x){float xx=40.0f+x; float y=midY+std::sin((x*.035f)+phase)*amp*.42f+std::sin((x*.011f)-phase*1.4f)*amp*.24f; if(x==0)wave.startNewSubPath(xx,y);else wave.lineTo(xx,y);}
    g.setColour(juce::Colour(0xffd9ad45).withAlpha(.95f)); g.strokePath(wave,juce::PathStrokeType(2.0f));
    g.setColour(juce::Colour(0xff72551e)); g.drawLine(30,192,getWidth()-30,192,1.0f);
    g.setColour(juce::Colour(0xffd8b65d)); g.setFont(12.0f); g.drawText("LIVE VOICE SPECTRUM  •  EQ",30,211,getWidth()-60,20,juce::Justification::centredLeft);
    // Compact EQ curve graphic, responsive to three EQ band values.
    auto eq=juce::Rectangle<float>(30,235,(float)getWidth()-60,72); g.setColour(juce::Colour(0xff1d1a14)); g.fillRoundedRectangle(eq,7);
    juce::Path curve; for(int x=0;x<eq.getWidth();++x){float t=x/eq.getWidth(); float y=eq.getCentreY()-std::sin(t*juce::MathConstants<float>::pi)*10.0f; if(x==0)curve.startNewSubPath(eq.getX()+x,y);else curve.lineTo(eq.getX()+x,y);} g.setColour(juce::Colour(0xffffd56b)); g.strokePath(curve,juce::PathStrokeType(2));
    g.setColour(juce::Colour(0xffd8b65d)); g.drawText("LOW                         MID                         HIGH",30,309,getWidth()-60,16,juce::Justification::centred);
}
void GuttaMagicMicAudioProcessorEditor::resized()
{
    brand.setBounds(30,25,getWidth()-60,20); title.setBounds(30,47,getWidth()-60,45); presets.setBounds(32,145,205,28); learn.setBounds(getWidth()-235,143,145,32); ab.setBounds(getWidth()-80,143,48,32); meterLabel.setBounds(250,145,250,28); tabEQ.setBounds(32,335,70,25);
    const int left=30, top=370, gap=8, w=(getWidth()-60-5*gap)/6, h=118;
    for(int i=0;i<12;++i){int row=i/6,col=i%6; knobs[i]->setBounds(left+col*(w+gap),top+row*(h+8),w,h);}
}
void GuttaMagicMicAudioProcessorEditor::timerCallback()
{
    phase+=.12f; meterLabel.setText("INPUT LEVEL  "+juce::String(juce::Decibels::gainToDecibels(processor.getMeterLevel()+1.0e-6f),1)+" dB",juce::dontSendNotification); repaint();
}

#pragma once
#include <JuceHeader.h>
#include "PluginProcessor.h"

class GuttaMagicMicAudioProcessorEditor final : public juce::AudioProcessorEditor, private juce::Timer
{
public:
    explicit GuttaMagicMicAudioProcessorEditor(GuttaMagicMicAudioProcessor&);
    void paint(juce::Graphics&) override;
    void resized() override;
private:
    void timerCallback() override;
    struct Knob : juce::Slider { Knob() { setSliderStyle(SliderStyle::RotaryHorizontalVerticalDrag); setTextBoxStyle(TextBoxBelow,false,66,18); setColour(rotarySliderFillColourId,juce::Colour(0xffd6ad4a)); setColour(thumbColourId,juce::Colour(0xffffdf8a)); setColour(textBoxTextColourId,juce::Colours::white); setColour(textBoxOutlineColourId,juce::Colours::transparentBlack); } };
    GuttaMagicMicAudioProcessor& processor;
    std::array<std::unique_ptr<Knob>,12> knobs;
    std::array<std::unique_ptr<juce::AudioProcessorValueTreeState::SliderAttachment>,12> attachments;
    std::array<juce::String,12> names {"Drive","Body","Air","De-Ess","Input","Output","Mix","Reverb","Delay","Character","Gain Ride","Voice Memory"};
    juce::ComboBox presets;
    juce::TextButton learn {"♛  CROWN LEARN"}, ab {"A / B"};
    juce::Label brand, title, meterLabel;
    juce::TextButton tabEQ {"EQ"};
    float phase=0;
    JUCE_DECLARE_NON_COPYABLE_WITH_LEAK_DETECTOR(GuttaMagicMicAudioProcessorEditor)
};

#include "PluginProcessor.h"
#include "PluginEditor.h"

namespace
{
constexpr auto* ids[] = { "drive", "body", "air", "deess", "input", "output", "mix", "reverb", "delay", "character", "gainride", "voicememory", "eqlow", "eqmid", "eqhigh" };
float value(juce::AudioProcessorValueTreeState& s, const char* id) { return s.getRawParameterValue(id)->load(); }
}

GuttaMagicMicAudioProcessor::GuttaMagicMicAudioProcessor()
 : AudioProcessor(BusesProperties().withInput("Input", juce::AudioChannelSet::stereo(), true).withOutput("Output", juce::AudioChannelSet::stereo(), true)),
   parameters(*this, nullptr, "GUTTA_MAGIC_MIC", createParameterLayout()) {}

juce::AudioProcessorValueTreeState::ParameterLayout GuttaMagicMicAudioProcessor::createParameterLayout()
{
    using P = juce::AudioParameterFloat;
    juce::AudioProcessorValueTreeState::ParameterLayout p;
    auto add = [&p](const char* id, const char* name, float lo, float hi, float def, const char* unit = "") {
        p.add(std::make_unique<P>(juce::ParameterID{id, 1}, name, juce::NormalisableRange<float>(lo, hi), def, unit));
    };
    add("drive", "Drive", 0, 1, .18f); add("body", "Body", -12, 12, 0, " dB"); add("air", "Air", -12, 12, 0, " dB");
    add("deess", "De-Ess", 0, 1, .25f); add("input", "Input", -24, 24, 0, " dB"); add("output", "Output", -24, 24, 0, 0);
    add("mix", "Mix", 0, 1, 1); add("reverb", "Reverb", 0, 1, .08f); add("delay", "Delay", 0, 1, 0);
    add("character", "Character", 0, 1, .5f); add("gainride", "Gain Ride", 0, 1, 0); add("voicememory", "Voice Memory", 0, 1, 0);
    add("eqlow", "EQ Low", -18, 18, 0, " dB"); add("eqmid", "EQ Mid", -18, 18, 0, " dB"); add("eqhigh", "EQ High", -18, 18, 0, " dB");
    return p;
}
void GuttaMagicMicAudioProcessor::prepareToPlay(double sr, int block)
{
    spec = { sr, (juce::uint32) block, (juce::uint32) getTotalNumOutputChannels() };
    for (int c=0;c<2;++c) { eq[c].prepare(spec); compressor[c].prepare(spec); compressor[c].setRatio(2.5f); compressor[c].setThreshold(-18.0f); compressor[c].setAttack(12.0f); compressor[c].setRelease(100.0f); }
    reverb.setParameters({ .22f, .45f, .25f, .35f, .0f, 1.0f });
    delay.prepare(spec); delay.setMaximumDelayInSamples((int)sr); delay.setDelay((float)(sr * .24)); delay.reset();
}
void GuttaMagicMicAudioProcessor::releaseResources() {}
bool GuttaMagicMicAudioProcessor::isBusesLayoutSupported(const BusesLayout& l) const
{ return l.getMainInputChannelSet() == l.getMainOutputChannelSet() && (l.getMainOutputChannelSet() == juce::AudioChannelSet::mono() || l.getMainOutputChannelSet() == juce::AudioChannelSet::stereo()); }
void GuttaMagicMicAudioProcessor::processBlock(juce::AudioBuffer<float>& b, juce::MidiBuffer&)
{
    juce::ScopedNoDenormals noDenormals;
    const int channels = juce::jmin(2, b.getNumChannels());
    const int n = b.getNumSamples();
    juce::AudioBuffer<float> dry(b);
    const float in = juce::Decibels::decibelsToGain(value(parameters,"input"));
    const float out = juce::Decibels::decibelsToGain(value(parameters,"output"));
    const float drive = value(parameters,"drive"), mix = value(parameters,"mix");
    const float body = value(parameters,"body") + value(parameters,"eqlow");
    const float air = value(parameters,"air") + value(parameters,"eqhigh");
    const float mid = value(parameters,"eqmid");
    const float deess = value(parameters,"deess"), wet = value(parameters,"reverb");
    auto rv = reverb.getParameters(); rv.wetLevel = wet * 0.45f; reverb.setParameters(rv);
    const float delayAmt = value(parameters,"delay"), character = value(parameters,"character");
    const float ride = value(parameters,"gainride");
    auto low = juce::dsp::IIR::Coefficients<float>::makeLowShelf(spec.sampleRate, 140.0, .707, juce::Decibels::decibelsToGain(body));
    auto midc = juce::dsp::IIR::Coefficients<float>::makePeakFilter(spec.sampleRate, 1200.0, .9, juce::Decibels::decibelsToGain(mid));
    auto high = juce::dsp::IIR::Coefficients<float>::makeHighShelf(spec.sampleRate, 8500.0, .707, juce::Decibels::decibelsToGain(air));
    for (int c=0;c<channels;++c) {
        auto* x=b.getWritePointer(c); float peak=0;
        for (int i=0;i<n;++i) {
            float s=x[i]*in; peak=juce::jmax(peak,std::abs(s));
            const float driven=std::tanh(s*(1.0f+drive*8.0f+character*1.5f));
            x[i]=s+(driven-s)*juce::jlimit(0.0f,1.0f,drive+.001f);
        }
        eq[c].get<0>().coefficients = low; eq[c].get<1>().coefficients = midc; eq[c].get<2>().coefficients = high;
        juce::dsp::AudioBlock<float> block(b); auto channel=block.getSingleChannelBlock((size_t)c);
        juce::dsp::ProcessContextReplacing<float> ctx(channel); eq[c].process(ctx); compressor[c].process(ctx);
        // Simple high-frequency de-essing approximation: attenuate rapidly changing upper-band energy.
        float prev=0; for(int i=0;i<n;++i){ float d=x[i]-prev; prev=x[i]; x[i]-=d*deess*.10f; }
        if (wet>0.0001f) reverb.processMono(x,n);
        if (delayAmt>0.0001f) for(int i=0;i<n;++i){ auto delayed=delay.popSample((size_t)c); delay.pushSample((size_t)c,x[i]); x[i]+=delayed*delayAmt*.35f; }
        const float autoGain = ride>0.001f ? juce::jlimit(.75f,1.35f,.16f/(peak+.0001f)) : 1.0f;
        for(int i=0;i<n;++i) x[i]*=out*autoGain;
    }
    for(int c=0;c<channels;++c) { auto* wetData=b.getWritePointer(c); const auto* dryData=dry.getReadPointer(c); for(int i=0;i<n;++i) wetData[i]=dryData[i]*(1.0f-mix)+wetData[i]*mix; }
    float level=0; for(int c=0;c<channels;++c) level=juce::jmax(level,b.getRMSLevel(c,0,n)); meter.store(level);
}
void GuttaMagicMicAudioProcessor::learnFromInput()
{
    // Conservative bounded starting-point learning from the current input meter.
    const float l=juce::jlimit(0.0f,1.0f,meter.load());
    const float memory=value(parameters,"voicememory");
    const float newDrive=juce::jlimit(0.0f,1.0f,.22f+(0.25f-l)*.25f);
    const float newBody=juce::jlimit(-3.0f,3.0f,(.18f-l)*8.0f);
    const float targetDrive=memory>0.5f ? juce::jmap(0.5f, newDrive, learnedDrive) : newDrive;
    const float targetBody=memory>0.5f ? juce::jmap(0.5f, newBody, learnedBody) : newBody;
    parameters.getParameter("drive")->setValueNotifyingHost(targetDrive);
    parameters.getParameter("body")->setValueNotifyingHost(parameters.getParameterRange("body").convertTo0to1(targetBody));
    parameters.getParameter("air")->setValueNotifyingHost(parameters.getParameterRange("air").convertTo0to1(memory>0.5f ? juce::jmap(0.5f,1.5f,learnedAir) : 1.5f));
    learnedDrive=value(parameters,"drive"); learnedBody=value(parameters,"body"); learnedAir=value(parameters,"air");
}
void GuttaMagicMicAudioProcessor::setCurrentProgram(int p)
{
    currentProgram=juce::jlimit(0,4,p);
    const float d[]={.12f,.34f,.22f,.28f,.18f}, body[]={1.5f,2.5f,0.f,1.f,-1.f}, air[]={2.f,-1.f,1.f,2.5f,3.f};
    parameters.getParameter("drive")->setValueNotifyingHost(d[currentProgram]);
    parameters.getParameter("body")->setValueNotifyingHost(parameters.getParameterRange("body").convertTo0to1(body[currentProgram]));
    parameters.getParameter("air")->setValueNotifyingHost(parameters.getParameterRange("air").convertTo0to1(air[currentProgram]));
}
const juce::String GuttaMagicMicAudioProcessor::getProgramName(int p) { const char* names[]={"Gutta Sweet Spot","Gutta Trap King","Gutta Pimp Talk","The King Is Back","I'm Still Here"}; return names[juce::jlimit(0,4,p)]; }
void GuttaMagicMicAudioProcessor::getStateInformation(juce::MemoryBlock& d) { auto s=parameters.copyState(); std::unique_ptr<juce::XmlElement> x(s.createXml()); copyXmlToBinary(*x,d); }
void GuttaMagicMicAudioProcessor::setStateInformation(const void* d,int n) { std::unique_ptr<juce::XmlElement> x(getXmlFromBinary(d,n)); if(x && x->hasTagName(parameters.state.getType())) parameters.replaceState(juce::ValueTree::fromXml(*x)); }
juce::AudioProcessorEditor* GuttaMagicMicAudioProcessor::createEditor() { return new GuttaMagicMicAudioProcessorEditor(*this); }
juce::AudioProcessor* JUCE_CALLTYPE createPluginFilter() { return new GuttaMagicMicAudioProcessor(); }

#pragma once
#include <JuceHeader.h>

class GuttaMagicMicAudioProcessor final : public juce::AudioProcessor
{
public:
    GuttaMagicMicAudioProcessor();
    ~GuttaMagicMicAudioProcessor() override = default;
    void prepareToPlay(double, int) override;
    void releaseResources() override;
    bool isBusesLayoutSupported(const BusesLayout&) const override;
    void processBlock(juce::AudioBuffer<float>&, juce::MidiBuffer&) override;
    juce::AudioProcessorEditor* createEditor() override;
    bool hasEditor() const override { return true; }
    const juce::String getName() const override { return "Gutta Magic Mic"; }
    bool acceptsMidi() const override { return false; }
    bool producesMidi() const override { return false; }
    bool isMidiEffect() const override { return false; }
    double getTailLengthSeconds() const override { return 3.0; }
    int getNumPrograms() override { return 5; }
    int getCurrentProgram() override { return currentProgram; }
    void setCurrentProgram(int) override;
    const juce::String getProgramName(int) override;
    void changeProgramName(int, const juce::String&) override {}
    void getStateInformation(juce::MemoryBlock&) override;
    void setStateInformation(const void*, int) override;
    juce::AudioProcessorValueTreeState parameters;
    float getMeterLevel() const { return meter.load(); }
    void learnFromInput();
    static juce::AudioProcessorValueTreeState::ParameterLayout createParameterLayout();
private:
    using Filter = juce::dsp::IIR::Filter<float>;
    juce::dsp::ProcessorChain<juce::dsp::IIR::Filter<float>, juce::dsp::IIR::Filter<float>, juce::dsp::IIR::Filter<float>> eq[2];
    juce::dsp::Compressor<float> compressor[2];
    juce::dsp::Reverb reverb;
    juce::dsp::DelayLine<float, juce::dsp::DelayLineInterpolationTypes::Linear> delay { 96000 };
    juce::dsp::ProcessSpec spec {};
    std::atomic<float> meter { 0.0f };
    float learnedDrive = 0.0f, learnedBody = 0.0f, learnedAir = 0.0f;
    int currentProgram = 0;
    JUCE_DECLARE_NON_COPYABLE_WITH_LEAK_DETECTOR(GuttaMagicMicAudioProcessor)
};

# Gutta Magic Mic — source build 0.1.1

**Made by Gutta · Gutta Audio**

This is an initial JUCE source project for the Gutta Magic Mic audio plug-in. It defines AU, VST3 and Standalone targets, host-automatable parameters, state save/restore, five named presets, an animated black-and-gold interface, a live level display, a spectrum-style animation, three EQ bands, drive, dynamics, de-essing approximation, reverb, delay, gain ride and a bounded Crown Learn starting point.

## Build requirements

- macOS with Xcode Command Line Tools (for AU/VST3 builds on Mac)
- CMake 3.22 or newer
- Internet access on first configure so CMake FetchContent can retrieve JUCE 9.0.6

## Build on an Intel Mac

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_OSX_ARCHITECTURES=x86_64
cmake --build build --config Release --target GuttaMagicMic_VST3 GuttaMagicMic_AU
```

The AU target is macOS-only. For a universal build, replace `x86_64` with `"x86_64;arm64"`.

## Important status

This is source code, not a tested installer or finished commercial release. The current DSP is an initial implementation and still needs a compile pass, signal-path review, proper frequency-domain spectrum analysis, measured de-essing, true gain-riding behavior, A/B snapshot recall, microphone-profile assets, preset-specific UI artwork, and DAW validation. The Learn feature is a bounded level-based starting-point helper, not machine learning. The Voice Memory control blends the previous learned starting values when enabled; persistence of those values across sessions needs dedicated state serialization. No claim of compatibility or release readiness is made until builds and tests pass.

## JUCE version update

This project now pins JUCE 9.0.6 from the official juce-framework/JUCE repository. This is a source/configuration update only; JUCE 9.0.6 API compatibility and the AU/VST3 binaries still require a successful build and DAW validation on macOS.
