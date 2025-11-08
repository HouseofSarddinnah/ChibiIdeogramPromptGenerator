# ChibiIdeoimport React, { useState, useCallback, ChangeEvent, useEffect } from 'react';
import { FormData, Option } from './types';
import { initialFormData, WORD_BANK, PLANNER_THEMES, SKIN_TONES_BY_ETHNICITY } from './constants';
import { buildPrompt } from './services/promptService';
import { getRandomizedForm } from './services/randomizerService';
import Header from './components/Header';
import Section from './components/Section';
import SelectInput from './components/SelectInput';
import TextInput from './components/TextInput';
import OutputDisplay from './components/OutputDisplay';
import Notification from './components/Notification';

const App: React.FC = () => {
    const [formData, setFormData] = useState<FormData>(initialFormData);
    const [prompts, setPrompts] = useState<string[]>([]);
    const [notification, setNotification] = useState<string | null>(null);
    const [plannerTypeOptions, setPlannerTypeOptions] = useState<Option[]>([]);

    useEffect(() => {
        const categoryKey = formData.plannerCategory as keyof typeof PLANNER_THEMES;
        const newOptions = PLANNER_THEMES[categoryKey]?.map(p => ({ label: p.label, value: p.value })) || [];
        setPlannerTypeOptions(newOptions);
    }, [formData.plannerCategory]);


    const showNotification = (message: string) => {
        setNotification(message);
        setTimeout(() => setNotification(null), 3000);
    };

    const handleChange = useCallback((e: ChangeEvent<HTMLSelectElement | HTMLInputElement>) => {
        const { id, value } = e.target;
        
        if (id === 'ethnicity') {
            const tonesForNewEthnicity = SKIN_TONES_BY_ETHNICITY[value] || WORD_BANK.skinTone || [];
            const newSkinTone = tonesForNewEthnicity.length > 0 ? tonesForNewEthnicity[0] : initialFormData.skinTone;
            setFormData(prev => ({
                ...prev,
                ethnicity: value,
                skinTone: newSkinTone
            }));
        } else if (id === 'plannerCategory') {
            const categoryKey = value as keyof typeof PLANNER_THEMES;
            const firstPlannerType = PLANNER_THEMES[categoryKey]?.[0];
            setFormData(prev => ({ 
                ...prev, 
                plannerCategory: value,
                plannerType: firstPlannerType?.value || 'none',
                plannerPropCombination: firstPlannerType?.prop || 'none'
            }));
        } else if (id === 'plannerType') {
            const categoryKey = formData.plannerCategory as keyof typeof PLANNER_THEMES;
            const selectedPlanner = PLANNER_THEMES[categoryKey]?.find(p => p.value === value);
            setFormData(prev => ({
                ...prev,
                plannerType: value,
                plannerPropCombination: selectedPlanner?.prop || 'none'
            }));
        } else {
            setFormData(prev => ({ ...prev, [id]: value }));
        }
    }, [formData.plannerCategory]);
    
    const generatePrompts = (count: number) => {
        if (count === 1) {
            const newPrompt = buildPrompt(formData);
            setPrompts([newPrompt]);
            return;
        }

        const newPrompts = Array.from({ length: count }, () => {
             const tempForm = { ...formData };
             // simple variation for multiple prompts
             const highlights = WORD_BANK.hairHighlights ?? [];
             if(Math.random() > 0.5 && highlights.length > 0){
                tempForm.hairHighlights = highlights[Math.floor(Math.random() * highlights.length)];
             }
             return buildPrompt(tempForm);
        });
        setPrompts(newPrompts);
    };
    
    const handleRandomize = () => {
        setFormData(getRandomizedForm());
        showNotification('Smart randomized prompt generated! ✨');
    };
    
    const handleClearOutfit = () => {
       setFormData(prev => ({
            ...prev,
            outfitCategory: initialFormData.outfitCategory,
            outfitStyle: initialFormData.outfitStyle,
            outfitColor: initialFormData.outfitColor,
            topDescription: initialFormData.topDescription,
            bottomDescription: initialFormData.bottomDescription,
            indianOutfit: initialFormData.indianOutfit,
            headwear: initialFormData.headwear,
            layeredOuterwear: initialFormData.layeredOuterwear,
            layeredTop: initialFormData.layeredTop,
            layeredScarf: initialFormData.layeredScarf,
            layeredHat: initialFormData.layeredHat,
            layeredGloves: initialFormData.layeredGloves,
            gownStyle: initialFormData.gownStyle,
            themedCostume: initialFormData.themedCostume,
            summerOutfit: initialFormData.summerOutfit,
            christmasOutfit: initialFormData.christmasOutfit,
            valentinesOutfit: initialFormData.valentinesOutfit,
            chicAutumnOutfit: initialFormData.chicAutumnOutfit,
            chicWinterOutfit: initialFormData.chicWinterOutfit,
            chicStreetStyle: initialFormData.chicStreetStyle,
            businessChicOutfit: initialFormData.businessChicOutfit,
            elegantProfessionalStyle: initialFormData.elegantProfessionalStyle,
            luxeChicStyle: initialFormData.luxeChicStyle,
            plannerCategory: initialFormData.plannerCategory,
            plannerType: initialFormData.plannerType,
            plannerPalette: initialFormData.plannerPalette,
            plannerPropCombination: initialFormData.plannerPropCombination,
            sceneDescription: initialFormData.sceneDescription,
            lightingDescription: initialFormData.lightingDescription,
            extraDescription: '',
            eyeType: 'none',
            freckles: 'none',
            jewelry: 'none',
       }));
       showNotification('Outfit & Scene cleared.');
    };

    const clearPrompts = () => {
        setPrompts([]);
        showNotification('Prompts cleared! 🧹');
    };

    const toOptions = (key: keyof FormData): Option[] => {
      const values = WORD_BANK[key] || [];
      return values.map(v => ({ value: v, label: v.charAt(0).toUpperCase() + v.slice(1).replace(/_/g, ' ') }));
    };

    const currentSkinToneOptions = (SKIN_TONES_BY_ETHNICITY[formData.ethnicity] || WORD_BANK.skinTone || [])
        .map(v => ({ value: v, label: v.charAt(0).toUpperCase() + v.slice(1).replace(/_/g, ' ') }));

    return (
        <div className="max-w-7xl mx-auto p-4 sm:p-6">
            <Header />
            <Notification message={notification} />

            <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
                <main className="lg:col-span-2 space-y-4">
                    <Section title="🎨 Basic Information">
                        <div className="grid grid-cols-1 md:grid-cols-3 gap-3">
                            <SelectInput label="Ethnicity" id="ethnicity" value={formData.ethnicity} onChange={handleChange} options={toOptions('ethnicity')} />
                            <SelectInput label="Skin Tone" id="skinTone" value={formData.skinTone} onChange={handleChange} options={currentSkinToneOptions} />
                            <SelectInput label="Age" id="age" value={formData.age} onChange={handleChange} options={toOptions('age')} />
                        </div>
                    </Section>

                    <Section title="💄 Facial Features">
                        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-3">
                            <SelectInput label="Lip Color" id="lipColor" value={formData.lipColor} onChange={handleChange} options={toOptions('lipColor')} />
                            <SelectInput label="Eye Color" id="eyeColor" value={formData.eyeColor} onChange={handleChange} options={toOptions('eyeColor')} />
                            <SelectInput label="Eyeliner Style" id="eyelinerStyle" value={formData.eyelinerStyle} onChange={handleChange} options={toOptions('eyelinerStyle')} />
                            <SelectInput label="Eyeshadow Colors" id="eyeshadowColors" value={formData.eyeshadowColors} onChange={handleChange} options={toOptions('eyeshadowColors')} />
                        </div>
                    </Section>

                    <Section title="✨ Extra Details">
                         <div className="grid grid-cols-1 md:grid-cols-2 gap-3">
                            <SelectInput label="Freckles" id="freckles" value={formData.freckles} onChange={handleChange} options={toOptions('freckles')} />
                            <SelectInput label="Jewelry" id="jewelry" value={formData.jewelry} onChange={handleChange} options={toOptions('jewelry')} />
                        </div>
                    </Section>
                    
                    <Section title="💅 Nails">
                        <div className="grid grid-cols-1">
                            <SelectInput label="Nail Style" id="nailStyle" value={formData.nailStyle} onChange={handleChange} options={toOptions('nailStyle')} />
                        </div>
                    </Section>
                    
                    <Section title="👓 Eyewear">
                        <div className="grid grid-cols-1 md:grid-cols-3 gap-3">
                            <SelectInput label="Eye Type" id="eyeType" value={formData.eyeType} onChange={handleChange} options={toOptions('eyeType')} />
                            <SelectInput label="Frame Shape" id="frameShape" value={formData.frameShape} onChange={handleChange} options={toOptions('frameShape')} disabled={formData.eyeType === 'none'} />
                            <SelectInput label="Frame Color" id="frameColor" value={formData.frameColor} onChange={handleChange} options={toOptions('frameColor')} disabled={formData.eyeType === 'none'} />
                        </div>
                    </Section>

                    <Section title="💇‍♀️ Hair">
                        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-3">
                            <SelectInput label="Hair Color" id="hairColor" value={formData.hairColor} onChange={handleChange} options={toOptions('hairColor')} />
                            <SelectInput label="Hair Style" id="hairDescription" value={formData.hairDescription} onChange={handleChange} options={toOptions('hairDescription')} />
                            <SelectInput label="Hair Highlights" id="hairHighlights" value={formData.hairHighlights} onChange={handleChange} options={toOptions('hairHighlights')} />
                            <SelectInput label="Hair Accessory" id="hairAccessory" value={formData.hairAccessory} onChange={handleChange} options={toOptions('hairAccessory')} />
                        </div>
                    </Section>

                    <Section title="👗 Outfit">
                        <SelectInput label="Outfit Category" id="outfitCategory" value={formData.outfitCategory} onChange={handleChange} options={toOptions('outfitCategory')} />

                        {['Detailed Outfit', 'Formal Gown', 'Summer Outfit', 'Valentines Outfit', 'Christmas Outfit'].includes(formData.outfitCategory) && (
                            <div className="grid grid-cols-1 mt-3">
                                <SelectInput label="Outfit Color" id="outfitColor" value={formData.outfitColor} onChange={handleChange} options={toOptions('outfitColor')} />
                            </div>
                        )}
                        
                        {formData.outfitCategory === 'Detailed Outfit' && (
                            <div className="grid grid-cols-1 md:grid-cols-3 gap-3 mt-3">
                               <SelectInput label="Outfit Style" id="outfitStyle" value={formData.outfitStyle} onChange={handleChange} options={toOptions('outfitStyle')} />
                               <SelectInput label="Top Description" id="topDescription" value={formData.topDescription} onChange={handleChange} options={toOptions('topDescription')} />
                               <SelectInput label="Bottom Description" id="bottomDescription" value={formData.bottomDescription} onChange={handleChange} options={toOptions('bottomDescription')} />
                            </div>
                        )}

                        {formData.outfitCategory === 'Indian Outfit' && (
                            <div className="grid grid-cols-1 mt-3">
                                <SelectInput label="Indian Outfit" id="indianOutfit" value={formData.indianOutfit} onChange={handleChange} options={toOptions('indianOutfit')} />
                            </div>
                        )}

                        {formData.outfitCategory === 'Formal Gown' && (
                            <div className="grid grid-cols-1 mt-3">
                                <SelectInput label="Gown Style" id="gownStyle" value={formData.gownStyle} onChange={handleChange} options={toOptions('gownStyle')} />
                            </div>
                        )}

                        {formData.outfitCategory === 'Themed Costume' && (
                            <div className="grid grid-cols-1 mt-3">
                                <SelectInput label="Costume Theme" id="themedCostume" value={formData.themedCostume} onChange={handleChange} options={toOptions('themedCostume')} />
                            </div>
                        )}
                        
                        {['Winter Wear', 'Autumn Wear'].includes(formData.outfitCategory) && (
                            <div className="mt-3">
                                <h3 className="text-sm font-medium text-gray-700 mb-2">Layered Wear</h3>
                                <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-3">
                                    <SelectInput label="Outerwear" id="layeredOuterwear" value={formData.layeredOuterwear} onChange={handleChange} options={toOptions('layeredOuterwear')} />
                                    <SelectInput label="Top / Sweater" id="layeredTop" value={formData.layeredTop} onChange={handleChange} options={toOptions('layeredTop')} />
                                    <SelectInput label="Scarf" id="layeredScarf" value={formData.layeredScarf} onChange={handleChange} options={toOptions('layeredScarf')} />
                                    <SelectInput label="Hat" id="layeredHat" value={formData.layeredHat} onChange={handleChange} options={toOptions('layeredHat')} />
                                    <SelectInput label="Gloves" id="layeredGloves" value={formData.layeredGloves} onChange={handleChange} options={toOptions('layeredGloves')} />
                                </div>
                            </div>
                        )}

                        {formData.outfitCategory === 'Chic Autumn Outfit' && (
                             <div className="grid grid-cols-1 mt-3">
                                 <SelectInput label="Autumn Style" id="chicAutumnOutfit" value={formData.chicAutumnOutfit} onChange={handleChange} options={toOptions('chicAutumnOutfit')} />
                            </div>
                        )}

                        {formData.outfitCategory === 'Chic Winter Outfit' && (
                             <div className="grid grid-cols-1 mt-3">
                                 <SelectInput label="Winter Style" id="chicWinterOutfit" value={formData.chicWinterOutfit} onChange={handleChange} options={toOptions('chicWinterOutfit')} />
                            </div>
                        )}

                         {formData.outfitCategory === 'Chic Street Style' && (
                             <div className="grid grid-cols-1 mt-3">
                                 <SelectInput label="Street Style" id="chicStreetStyle" value={formData.chicStreetStyle} onChange={handleChange} options={toOptions('chicStreetStyle')} />
                            </div>
                        )}
                        
                        {formData.outfitCategory === 'Business Chic Outfit' && (
                             <div className="grid grid-cols-1 mt-3">
                                 <SelectInput label="Business Style" id="businessChicOutfit" value={formData.businessChicOutfit} onChange={handleChange} options={toOptions('businessChicOutfit')} />
                            </div>
                        )}

                        {formData.outfitCategory === 'Elegant Professional Style' && (
                             <div className="grid grid-cols-1 mt-3">
                                 <SelectInput label="Professional Style" id="elegantProfessionalStyle" value={formData.elegantProfessionalStyle} onChange={handleChange} options={toOptions('elegantProfessionalStyle')} />
                            </div>
                        )}

                        {formData.outfitCategory === 'Luxe & Chic Style' && (
                             <div className="grid grid-cols-1 mt-3">
                                 <SelectInput label="Luxe Style" id="luxeChicStyle" value={formData.luxeChicStyle} onChange={handleChange} options={toOptions('luxeChicStyle')} />
                            </div>
                        )}

                        {formData.outfitCategory === 'Summer Outfit' && (
                            <div className="grid grid-cols-1 mt-3">
                                <SelectInput label="Summer Outfit" id="summerOutfit" value={formData.summerOutfit} onChange={handleChange} options={toOptions('summerOutfit')} />
                            </div>
                        )}

                        {formData.outfitCategory === 'Christmas Outfit' && (
                            <div className="grid grid-cols-1 mt-3">
                                <SelectInput label="Christmas Outfit" id="christmasOutfit" value={formData.christmasOutfit} onChange={handleChange} options={toOptions('christmasOutfit')} />
                            </div>
                        )}

                        {formData.outfitCategory === 'Valentines Outfit' && (
                            <div className="grid grid-cols-1 mt-3">
                                <SelectInput label="Valentines Outfit" id="valentinesOutfit" value={formData.valentinesOutfit} onChange={handleChange} options={toOptions('valentinesOutfit')} />
                            </div>
                        )}
                        
                        {formData.outfitCategory === 'Planner Outfit' && (
                             <div className="grid grid-cols-1 md:grid-cols-3 gap-3 mt-3">
                                <SelectInput label="Planner Category" id="plannerCategory" value={formData.plannerCategory} onChange={handleChange} options={toOptions('plannerCategory')} />
                                <SelectInput label="Planner Type" id="plannerType" value={formData.plannerType} onChange={handleChange} options={plannerTypeOptions} />
                                <SelectInput label="Planner Color Palette" id="plannerPalette" value={formData.plannerPalette} onChange={handleChange} options={toOptions('plannerPalette')} />
                             </div>
                        )}

                         <div className="grid grid-cols-1 md:grid-cols-2 gap-3 mt-3">
                           <SelectInput label="Headwear" id="headwear" value={formData.headwear} onChange={handleChange} options={toOptions('headwear')} />
                        </div>
                         <div className="mt-3">
                             <TextInput label="Extra Description" id="extraDescription" value={formData.extraDescription} onChange={handleChange} placeholder="e.g. glittery accessories, magical aura..." />
                         </div>
                    </Section>
                    
                    <Section title="🎨 Style & Rendering">
                        <div className="grid grid-cols-1">
                            <SelectInput label="Art Style" id="style" value={formData.style} onChange={handleChange} options={toOptions('style')} />
                        </div>
                    </Section>

                    <Section title="🎬 Scene & Theme">
                        <div className="grid grid-cols-1 md:grid-cols-2 gap-3">
                           <SelectInput label="Scene Description" id="sceneDescription" value={formData.sceneDescription} onChange={handleChange} options={toOptions('sceneDescription')} disabled={formData.outfitCategory !== 'Detailed Outfit'} />
                           <SelectInput label="Lighting Description" id="lightingDescription" value={formData.lightingDescription} onChange={handleChange} options={toOptions('lightingDescription')} />
                        </div>
                         {formData.outfitCategory !== 'Detailed Outfit' && (
                            <p className="text-xs text-gray-500 mt-2">Scene is automatically set by the selected Outfit Category.</p>
                        )}
                    </Section>
                    
                     <Section title="🚀 Generation Controls">
                        <div className="flex gap-3 flex-wrap">
                            <button onClick={handleRandomize} className="px-4 py-2 rounded bg-pink-600 text-white hover:bg-pink-700 transition-colors">🎲 Generate Random</button>
                             <button onClick={handleClearOutfit} className="px-4 py-2 rounded bg-gray-500 text-white hover:bg-gray-600 transition-colors">🧹 Clear Outfit & Scene</button>
                            <button onClick={() => generatePrompts(1)} className="px-4 py-2 rounded border bg-white hover:bg-gray-50 transition-colors">Generate Prompt</button>
                            <button onClick={() => generatePrompts(4)} className="px-4 py-2 rounded border bg-white hover:bg-gray-50 transition-colors">Generate 4 Variations</button>
                        </div>
                    </Section>

                </main>
                <aside className="bg-white/80 backdrop-blur-sm p-5 rounded-lg shadow-lg">
                   <OutputDisplay prompts={prompts} onClear={clearPrompts} showNotification={showNotification}/>
                </aside>
            </div>
            
             <footer className="mt-10 text-center text-sm text-gray-500">
                Designed with 💖 by <span className="font-semibold text-pink-600">House of Star Designs</span>
            </footer>
        </div>
    );
};

export default App;import React from 'react';

const Header: React.FC = () => {
    return (
        <header className="mb-8 text-center">
            <h1 className="text-4xl sm:text-5xl font-bold text-pink-700 mb-2">💎 Chibi Ideogram Prompt Generator</h1>
            <p className="text-gray-600 max-w-2xl mx-auto">Create stunning chibi Bratz-style characters with detailed control over every feature</p>
        </header>
    );
};

export default Header;import React, { useState, useEffect } from 'react';

interface NotificationProps {
    message: string | null;
}

const Notification: React.FC<NotificationProps> = ({ message }) => {
    const [visible, setVisible] = useState(false);

    useEffect(() => {
        if (message) {
            setVisible(true);
            const timer = setTimeout(() => {
                setVisible(false);
            }, 2700); // hide slightly before the 3s timeout in App.tsx
            return () => clearTimeout(timer);
        }
    }, [message]);

    return (
        <div
            className={`fixed top-4 right-4 bg-gradient-to-r from-pink-500 to-rose-600 text-white px-6 py-3 rounded-lg shadow-lg z-50 transition-all duration-300 transform
                ${visible ? 'translate-x-0 opacity-100' : 'translate-x-full opacity-0'}`}
        >
            {message}
        </div>
    );
};

export default Notification;import React from 'react';

interface OutputDisplayProps {
    prompts: string[];
    onClear: () => void;
    showNotification: (message: string) => void;
}

const OutputDisplay: React.FC<OutputDisplayProps> = ({ prompts, onClear, showNotification }) => {
    
    const copyToClipboard = (text: string) => {
        navigator.clipboard.writeText(text).then(() => {
            showNotification('Prompt copied! 💄');
        }).catch(() => {
            showNotification('Could not copy to clipboard.');
        });
    };
    
    const copyWithNewline = (text: string) => {
        navigator.clipboard.writeText(text + '\n').then(() => {
            showNotification('Prompt copied with newline! ✨');
        });
    };

    const copyAll = () => {
        if (prompts.length === 0) return;
        const all = prompts.join('\n\n');
        copyToClipboard(all);
    };

    const downloadFile = (content: string, fileName: string, contentType: string) => {
        const blob = new Blob([content], { type: contentType });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = fileName;
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
    };

    const downloadTxt = () => {
        if (prompts.length === 0) return;
        const content = prompts.join('\n\n---\n\n');
        downloadFile(content, 'chibi_prompts.txt', 'text/plain;charset=utf-8');
        showNotification('Downloaded as TXT! 📁');
    };

    const downloadCSV = () => {
        if (prompts.length === 0) return;
        const header = ['prompt'];
        const rows = prompts.map(p => [`"${p.replace(/"/g, '""')}"`]);
        const csvContent = [header.join(','), ...rows.map(r => r.join(','))].join('\n');
        downloadFile(csvContent, 'chibi_prompts.csv', 'text/csv;charset=utf-8');
        showNotification('Downloaded as CSV! 📊');
    };

    return (
        <div>
            <div className="flex justify-between items-center mb-3">
                <h3 className="font-semibold text-lg text-gray-800">🔎 Preview & Output</h3>
                {prompts.length > 0 && (
                    <button onClick={onClear} className="px-3 py-1 rounded border text-xs text-gray-600 hover:bg-gray-100 transition-colors">Clear</button>
                )}
            </div>

            <div id="promptContainer" className="space-y-3 max-h-[60vh] overflow-y-auto pr-2">
                {prompts.length === 0 ? (
                    <div className="text-sm text-gray-500 p-4 bg-gray-50 rounded-md">
                        Click "Generate Prompt" to see the magic happen!
                    </div>
                ) : (
                    prompts.map((prompt, index) => (
                        <div key={index} className="p-3 bg-gray-50 rounded-md border border-gray-200">
                            <div className="text-xs text-gray-500 mb-2 font-medium">Prompt #{index + 1}</div>
                            <p className="whitespace-pre-wrap text-sm text-gray-700 mb-3 break-words">{prompt}</p>
                            <div className="flex gap-2 flex-wrap">
                                <button onClick={() => copyToClipboard(prompt)} className="px-3 py-1 text-xs rounded border bg-white hover:bg-gray-100 transition-colors">Copy</button>
                                <button onClick={() => copyWithNewline(prompt)} className="px-3 py-1 text-xs rounded border bg-white hover:bg-gray-100 transition-colors">Copy + Newline</button>
                            </div>
                        </div>
                    ))
                )}
            </div>

            {prompts.length > 0 && (
                 <div className="flex gap-2 mt-4 flex-wrap">
                    <button onClick={downloadTxt} className="px-3 py-2 rounded bg-pink-600 text-white text-sm hover:bg-pink-700 transition-colors">Download .txt</button>
                    <button onClick={downloadCSV} className="px-3 py-2 rounded border bg-white text-sm hover:bg-gray-50 transition-colors">Download .csv</button>
                    <button onClick={copyAll} className="px-3 py-2 rounded border bg-white text-sm hover:bg-gray-50 transition-colors">Copy all</button>
                </div>
            )}
             <div className="mt-4 text-xs text-gray-600 p-3 bg-pink-50 rounded-md">
                <strong>Tip:</strong> Paste the generated prompt into Ideogram or your preferred AI image generator for stunning chibi results!
            </div>
        </div>
    );
};

export default OutputDisplay;import React from 'react';

interface SectionProps {
    title: string;
    children: React.ReactNode;
}

const Section: React.FC<SectionProps> = ({ title, children }) => {
    return (
        <section className="bg-white/80 backdrop-blur-sm p-5 rounded-lg shadow-lg">
            <h2 className="text-xl font-semibold mb-4 text-gray-800">{title}</h2>
            {children}
        </section>
    );
};

export default Section;import React from 'react';
import { Option } from '../types';

interface SelectInputProps {
    label: string;
    id: string;
    value: string;
    onChange: (e: React.ChangeEvent<HTMLSelectElement>) => void;
    options: Option[];
    disabled?: boolean;
}

const SelectInput: React.FC<SelectInputProps> = ({ label, id, value, onChange, options, disabled = false }) => {
    return (
        <div>
            <label htmlFor={id} className="block text-xs font-medium text-gray-600 mb-1">{label}</label>
            <select
                id={id}
                value={value}
                onChange={onChange}
                disabled={disabled}
                className="w-full p-2 border border-gray-300 rounded-md shadow-sm focus:ring-pink-500 focus:border-pink-500 transition disabled:bg-gray-100 disabled:cursor-not-allowed"
            >
                {options.map(option => (
                    <option key={option.value} value={option.value}>{option.label}</option>
                ))}
            </select>
        </div>
    );
};

export default SelectInput;import React from 'react';

interface TextInputProps {
    label: string;
    id: string;
    value: string;
    onChange: (e: React.ChangeEvent<HTMLInputElement>) => void;
    placeholder: string;
}

const TextInput: React.FC<TextInputProps> = ({ label, id, value, onChange, placeholder }) => {
    return (
        <div>
            <label htmlFor={id} className="block text-xs font-medium text-gray-600 mb-1">{label}</label>
            <input
                type="text"
                id={id}
                value={value}
                onChange={onChange}
                placeholder={placeholder}
                className="w-full p-2 border border-gray-300 rounded-md shadow-sm focus:ring-pink-500 focus:border-pink-500 transition"
            />
        </div>
    );
};

export default TextInput;import { FormData, Option, ColorPalette } from './types';

export const initialFormData: FormData = {
  outfitCategory: 'Detailed Outfit',
  skinTone: 'porcelain',
  ethnicity: 'European',
  age: '22',
  lipColor: 'glossy pink',
  eyeColor: 'sparkling brown',
  eyelinerStyle: 'soft winged liner',
  eyeshadowColors: 'soft brown',
  nailStyle: 'manicured nude nails',
  eyeType: 'none',
  frameShape: 'round',
  frameColor: 'black',
  hairColor: 'jet black',
  hairDescription: 'long flowing',
  hairHighlights: 'none',
  hairAccessory: 'none',
  outfitStyle: 'glamorous party dress',
  outfitColor: 'none',
  topDescription: 'sparkly crop top',
  bottomDescription: 'mini skirt with tulle',
  indianOutfit: 'elegant sari',
  headwear: 'none',
  plannerCategory: 'PRODUCTIVITY & ORGANIZATION',
  plannerType: 'productivity_planner',
  plannerPalette: 'main',
  plannerPropCombination: 'laptop_planner',
  layeredOuterwear: 'elegant trench coat',
  layeredTop: 'cozy knitted sweater',
  layeredScarf: 'knitted scarf',
  layeredHat: 'knitted beanie',
  layeredGloves: 'knitted mittens',
  gownStyle: 'elegant ballgown',
  themedCostume: 'magical fairy',
  summerOutfit: 'boho chic sundress',
  christmasOutfit: 'cozy Christmas pajama set',
  valentinesOutfit: 'romantic cocktail dress',
  chicAutumnOutfit: 'knit_leather_combo',
  chicWinterOutfit: 'leather_shearling_combo',
  chicStreetStyle: 'plaid_coat_turtleneck',
  businessChicOutfit: 'red_blazer_dress',
  elegantProfessionalStyle: 'white_blazer_white_trousers',
  luxeChicStyle: 'sheer_blouse_jeans',
  freckles: 'none',
  jewelry: 'none',
  extraDescription: '',
  style: 'semi-realistic airbrushed',
  sceneDescription: 'a soft-focus enchanted garden backdrop',
  lightingDescription: 'soft rainbow glow',
};

export const SKIN_TONES_BY_ETHNICITY: { [key: string]: string[] } = {
  'European': ['porcelain', 'ivory', 'alabaster', 'pearl white', 'snow white', 'cream', 'fair-skinned', 'pale rose', 'milky white', 'moonlight pale', 'light peach', 'soft pink', 'peachy cream', 'vanilla', 'light beige', 'champagne', 'light sand', 'pale gold', 'light honey', 'soft yellow', 'warm beige', 'light olive', 'peachy beige', 'golden beige', 'warm sand', 'cool ivory', 'cool beige', 'neutral ivory', 'neutral beige'],
  'East Asian': ['ivory', 'light peach', 'soft yellow', 'light beige', 'peachy cream', 'vanilla', 'warm ivory', 'neutral ivory', 'porcelain', 'cream'],
  'South Asian': ['golden beige', 'warm sand', 'light caramel', 'honey wheat', 'warm ivory', 'light bronze', 'golden cream', 'golden tan', 'warm tan', 'medium beige', 'caramel', 'honey brown', 'medium olive', 'warm bronze', 'golden brown', 'amber', 'toffee', 'butterscotch'],
  'Indian': ['golden tan', 'warm tan', 'medium beige', 'caramel', 'honey brown', 'medium olive', 'warm bronze', 'golden brown', 'amber', 'toffee', 'butterscotch', 'deep caramel', 'rich bronze', 'warm copper', 'medium brown', 'chestnut', 'mahogany', 'deep olive', 'coffee brown', 'cocoa'],
  'Latina': ['light olive', 'peachy beige', 'golden beige', 'warm sand', 'light caramel', 'honey wheat', 'golden tan', 'warm tan', 'medium beige', 'caramel', 'honey brown', 'medium olive', 'warm bronze', 'golden brown', 'amber', 'toffee', 'sun-kissed'],
  'Middle Eastern': ['light olive', 'warm beige', 'golden beige', 'warm sand', 'medium beige', 'caramel', 'honey brown', 'medium olive', 'warm bronze', 'golden brown', 'amber'],
  'African': ['caramel', 'honey brown', 'medium olive', 'warm bronze', 'golden brown', 'amber', 'medium sand', 'toffee', 'butterscotch', 'deep caramel', 'rich bronze', 'warm copper', 'medium brown', 'chestnut', 'mahogany', 'deep olive', 'coffee brown', 'cocoa', 'mocha', 'cinnamon', 'russet', 'deep brown', 'dark chocolate', 'espresso', 'dark bronze', 'deep copper', 'dark caramel', 'burnt sienna', 'dark amber', 'deep mahogany', 'rich cocoa', 'dark mocha', 'deep chestnut', 'rich ebony', 'deep ebony', 'dark ebony', 'midnight brown', 'obsidian', 'onyx', 'jet black', 'deep espresso', 'rich chocolate', 'dark coffee', 'blackberry', 'deep umber'],
  'African American': ['caramel', 'honey brown', 'warm bronze', 'golden brown', 'toffee', 'deep caramel', 'rich bronze', 'warm copper', 'medium brown', 'chestnut', 'mahogany', 'coffee brown', 'cocoa', 'mocha', 'cinnamon', 'deep brown', 'dark chocolate', 'espresso', 'rich cocoa', 'dark mocha', 'rich ebony', 'deep ebony', 'obsidian', 'onyx'],
  'Pacific Islander': ['golden tan', 'warm tan', 'caramel', 'honey brown', 'warm bronze', 'golden brown', 'amber', 'toffee', 'sun-kissed'],
  'Native American': ['warm beige', 'light caramel', 'warm tan', 'medium beige', 'warm bronze', 'golden brown', 'amber', 'copper undertone', 'red undertone'],
  'Mixed heritage': ['peachy beige', 'golden beige', 'light caramel', 'honey wheat', 'warm ivory', 'light bronze', 'golden cream', 'golden tan', 'warm tan', 'medium beige', 'caramel', 'honey brown', 'medium olive', 'warm bronze', 'golden brown', 'amber', 'toffee', 'butterscotch', 'deep caramel', 'rich bronze', 'warm copper', 'medium brown', 'chestnut', 'mahogany'],
};


export const PLANNER_PROPS: { [key: string]: Option[] } = {
  'Self-Care & Wellness': [
    { value: 'candle_tea_mug', label: 'Candle + tea mug' },
    { value: 'face_mask_blanket', label: 'Face mask jar + cozy blanket' },
    { value: 'skincare_headband', label: 'Skincare bottle + headband' },
    { value: 'yoga_mat_water_bottle', label: 'Yoga mat + water bottle' },
    { value: 'journal_diffuser', label: 'Journal + essential oil diffuser' },
    { value: 'bath_bomb_towel', label: 'Bath bomb + folded towel' },
    { value: 'crystal_palo_santo', label: 'Healing crystal + palo santo stick' },
    { value: 'sleep_mask_herbal_tea', label: 'Sleep mask + cup of herbal tea' },
    { value: 'smoothie_wellness_book', label: 'Healthy smoothie + wellness book' },
  ],
  'Mental Health, Gratitude & Faith': [
    { value: 'bible_prayer_journal', label: 'Bible + prayer journal' },
    { value: 'gratitude_jar_pen', label: 'Gratitude jar + pen' },
    { value: 'cross_necklace_coffee', label: 'Cross necklace + coffee cup' },
    { value: 'affirmation_cards_candle', label: 'Affirmation cards + candle' },
    { value: 'book_highlighter', label: 'Book + highlighter' },
    { value: 'feather_journal', label: 'A single beautiful feather + journal' },
    { value: 'rosary_beads_prayer_book', label: 'Rosary beads + prayer book' },
    { value: 'coloring_book_pencils', label: 'Mindfulness coloring book + colored pencils' },
    { value: 'succulent_quote_card', label: 'Small potted succulent + positive quote card' },
  ],
  'Fitness, Health & Meal': [
    { value: 'dumbbell_smoothie', label: 'Dumbbell + smoothie cup' },
    { value: 'meal_prep_container_list', label: 'Meal prep container + grocery list' },
    { value: 'measuring_tape_water_bottle', label: 'Measuring tape + water bottle' },
    { value: 'recipe_book_spoon', label: 'Recipe book + wooden spoon' },
    { value: 'salad_bowl_tracker', label: 'Salad bowl + nutrition tracker' },
    { value: 'jump_rope_stopwatch', label: 'Jump rope + stopwatch' },
    { value: 'apple_fitness_tracker', label: 'Apple + fitness tracker watch' },
    { value: 'protein_shake_gloves', label: 'Protein shake bottle + workout gloves' },
    { value: 'chef_knife_cutting_board', label: 'Chef\'s knife + cutting board with vegetables' },
  ],
  'Beauty, Fashion & Lifestyle': [
    { value: 'makeup_brush_perfume', label: 'Makeup brush + perfume bottle' },
    { value: 'compact_mirror_lipstick', label: 'Compact mirror + lipstick' },
    { value: 'sunglasses_shopping_bag', label: 'Sunglasses + shopping bag' },
    { value: 'nail_polish_planner', label: 'Nail polish bottle + planner' },
    { value: 'hairdryer_phone', label: 'Hairdryer + phone' },
    { value: 'measuring_tape_sketchbook', label: 'Clothing measuring tape + fashion sketchbook' },
    { value: 'high_heel_handbag', label: 'A high heel shoe + designer handbag' },
    { value: 'eyeshadow_palette_brushes', label: 'Eyeshadow palette + makeup brush set' },
    { value: 'silk_scarf_earrings', label: 'A beautiful silk scarf + pair of elegant earrings' },
  ],
  'Business, Productivity & Goals': [
    { value: 'laptop_planner', label: 'Laptop + planner notebook' },
    { value: 'clipboard_pencil', label: 'Clipboard + pencil' },
    { value: 'coffee_cup_smartphone', label: 'Coffee cup + smartphone' },
    { value: 'todo_list_pen', label: 'To-do list + pen' },
    { value: 'calendar_sticky_notes', label: 'Calendar + sticky notes' },
    { value: 'business_cards_pen', label: 'Stack of business cards + professional pen' },
    { value: 'tablet_charts_stylus', label: 'Tablet with charts + stylus' },
    { value: 'motivational_book_highlighter', label: 'Motivational book + highlighter' },
    { value: 'headset_open_laptop', label: 'Headset + open laptop' },
  ],
  'Social Media, Content & Marketing': [
    { value: 'phone_ring_light', label: 'Phone + ring light' },
    { value: 'tablet_stylus', label: 'Tablet + stylus pen' },
    { value: 'microphone_camera', label: 'Microphone + camera' },
    { value: 'laptop_coffee_mug', label: 'Laptop + coffee mug' },
    { value: 'social_icon_card_binder', label: 'Social media icon card + binder' },
    { value: 'podcast_mic_headphones', label: 'Podcasting microphone + headphones' },
    { value: 'drone_controller_phone', label: 'Drone controller + phone' },
    { value: 'polaroids_content_calendar', label: 'Stack of polaroid photos + content calendar' },
    { value: 'storyboard_markers', label: 'Storyboard + markers' },
  ],
  'Budget, Finance & Business Goals': [
    { value: 'calculator_dollar_bills', label: 'Calculator + dollar bills' },
    { value: 'piggy_bank_notepad', label: 'Piggy bank + notepad' },
    { value: 'wallet_receipt', label: 'Wallet + receipt' },
    { value: 'credit_card_laptop', label: 'Credit card + laptop' },
    { value: 'money_bag_tracker', label: 'Money bag + goal tracker board' },
    { value: 'savings_jar_pen', label: 'A jar labeled "Savings" + a pen' },
    { value: 'checkbook_fountain_pen', label: 'A checkbook + a fountain pen' },
    { value: 'gold_coins_ledger', label: 'A pile of gold coins + a ledger book' },
    { value: 'stock_chart_tablet_coffee', label: 'Stock market chart on a tablet + coffee cup' },
  ],
  'Study, Academic & Homeschool': [
    { value: 'stack_of_books_pencil', label: 'Stack of books + pencil' },
    { value: 'grad_cap_clipboard', label: 'Graduation cap + clipboard' },
    { value: 'notebook_highlighter', label: 'Notebook + highlighter' },
    { value: 'coffee_mug_textbook', label: 'Coffee mug + open textbook' },
    { value: 'backpack_ruler', label: 'Backpack + ruler' },
    { value: 'globe_compass', label: 'A globe + a compass' },
    { value: 'protractor_calculator', label: 'A protractor + a graphing calculator' },
    { value: 'science_flask_goggles', label: 'A science flask + safety goggles' },
    { value: 'artist_palette_paintbrush', label: 'An artist\'s palette + paintbrush' },
  ],
  'Home, Cleaning & Family': [
    { value: 'cleaning_spray_checklist', label: 'Cleaning spray + checklist board' },
    { value: 'grocery_bag_notepad', label: 'Grocery bag + notepad' },
    { value: 'plant_pot_planner', label: 'Plant pot + planner' },
    { value: 'calendar_pen', label: 'Calendar + pen' },
    { value: 'baby_bottle_diaper_bag', label: 'Baby bottle + diaper bag' },
    { value: 'folded_towels_laundry_basket', label: 'Neatly folded towels + laundry basket' },
    { value: 'feather_duster_gloves', label: 'A feather duster + rubber gloves' },
    { value: 'crayons_child_drawing', label: 'A box of crayons + a child\'s drawing' },
    { value: 'measuring_cups_recipe_card', label: 'A set of measuring cups + a recipe card' },
  ],
  'Event, Holiday & Wedding': [
    { value: 'wrapped_gift_clipboard', label: 'Wrapped gift + checklist clipboard' },
    { value: 'bouquet_calendar', label: 'Bouquet of flowers + calendar' },
    { value: 'ring_box_planner', label: 'Wedding ring box + planner' },
    { value: 'christmas_ornament_mug', label: 'Christmas ornament + mug' },
    { value: 'party_balloon_notepad', label: 'Party balloon + notepad' },
    { value: 'invitations_calligraphy_pen', label: 'A stack of invitations + a calligraphy pen' },
    { value: 'wedding_cake_fork', label: 'A slice of wedding cake + a fork' },
    { value: 'champagne_flutes', label: 'A champagne bottle + two champagne flutes' },
    { value: 'party_popper_hat', label: 'A party popper + a festive hat' },
  ],
  'Travel & Vacation': [
    { value: 'suitcase_passport', label: 'Suitcase + passport' },
    { value: 'ticket_map', label: 'Airplane ticket + map' },
    { value: 'sunglasses_camera', label: 'Sunglasses + camera' },
    { value: 'travel_mug_journal', label: 'Travel mug + travel journal' },
    { value: 'phone_globe', label: 'Phone + mini globe' },
    { value: 'compass_vintage_map', label: 'A compass + a vintage map' },
    { value: 'seashell_sunscreen', label: 'A seashell + a bottle of sunscreen' },
    { value: 'binoculars_guide', label: 'A pair of binoculars + a guide book' },
    { value: 'sun_hat_tropical_drink', label: 'A floppy sun hat + a tropical drink' },
  ]
};

export const PLANNER_THEMES: { [key: string]: { label: string, value: string, outfit: string, aesthetic: string, prop: string }[] } = {
  'PRODUCTIVITY & ORGANIZATION': [
    { label: 'Productivity Planner', value: 'productivity_planner', outfit: 'a beige blazer, white shirt, high-waist trousers, and nude heels', aesthetic: 'Boss babe minimal chic', prop: 'laptop_planner' },
    { label: '2025 Life Planner', value: 'life_planner_2025', outfit: 'a cream turtleneck, plaid skirt, and brown boots', aesthetic: 'Cozy classic', prop: 'calendar_sticky_notes' },
    { label: 'Brain Dump Planner', value: 'brain_dump_planner', outfit: 'an oversized hoodie, messy bun, pastel joggers, and glasses', aesthetic: 'Creative comfy', prop: 'journal_diffuser' },
    { label: 'Goal Planner / Time Boxing', value: 'goal_planner', outfit: 'a smart-casual set with a button-up shirt, black leggings, and sneakers', aesthetic: 'Clean & focused', prop: 'todo_list_pen' },
    { label: 'Bright Personal Planner', value: 'bright_personal_planner', outfit: 'a neon blazer, statement earrings, and color-block pants', aesthetic: 'Bold & vibrant energy', prop: 'calendar_sticky_notes' },
  ],
  'READING & STUDY': [
    { label: 'Reading Planner / Journal', value: 'reading_planner', outfit: 'a knit cardigan, denim jeans, glasses, and cozy socks', aesthetic: 'Bookish cottagecore', prop: 'book_highlighter' },
    { label: 'Student Academic Planner', value: 'student_planner', outfit: 'a graphic tee, plaid skirt, and backpack', aesthetic: 'Preppy schoolcore', prop: 'notebook_highlighter' },
    { label: 'Study Planner', value: 'study_planner', outfit: 'a sweater vest, button-down shirt, and pleated skirt', aesthetic: 'Academic chic', prop: 'stack_of_books_pencil' },
    { label: 'Photography Planner', value: 'photography_planner', outfit: 'a denim jacket, cargo pants, with a camera strap worn crossbody', aesthetic: 'Creative urban casual', prop: 'microphone_camera' },
  ],
  'BUSINESS & CONTENT CREATION': [
    { label: 'Small Business Planner', value: 'small_business_planner', outfit: 'a blazer over a tank top, mom jeans, and loafers', aesthetic: 'Entrepreneur casual', prop: 'business_cards_pen' },
    { label: 'Blog Post Planner', value: 'blog_planner', outfit: 'a ruffle blouse, white jeans, and ballet flats', aesthetic: 'Feminine content creator', prop: 'laptop_coffee_mug' },
    { label: 'Branding Planner (Pink)', value: 'branding_planner', outfit: 'a pink power suit with pearl accessories', aesthetic: 'Boss babe aesthetic', prop: 'tablet_stylus' },
    { label: 'TikTok Planner', value: 'tiktok_planner', outfit: 'an oversized tee, biker shorts, and chunky sneakers', aesthetic: 'TikTok platform vibe', prop: 'phone_ring_light' },
    { label: 'Instagram Planner', value: 'instagram_planner', outfit: 'a floral mini dress with a statement bag', aesthetic: 'Instagram platform vibe', prop: 'phone_ring_light' },
    { label: 'Pinterest Planner', value: 'pinterest_planner', outfit: 'a neutral linen set with gold jewelry', aesthetic: 'Pinterest platform vibe', prop: 'tablet_stylus' },
    { label: 'YouTube Planner', value: 'youtube_planner', outfit: 'a comfy hoodie, joggers, and headphones', aesthetic: 'YouTube platform vibe', prop: 'microphone_camera' },
  ],
  'SELF-CARE, HEALTH & WELLNESS': [
    { label: 'Self Care / Love Journal', value: 'self_care_journal', outfit: 'a silk robe, fluffy slippers, and a headband', aesthetic: 'Soft girl cozy', prop: 'journal_diffuser' },
    { label: 'Wellness Planner', value: 'wellness_planner', outfit: 'a yoga set, zip-up jacket, and a water bottle', aesthetic: 'Health glow aesthetic', prop: 'yoga_mat_water_bottle' },
    { label: 'Habit Tracker', value: 'habit_tracker', outfit: 'a lounge set, scrunchie, and pastel socks', aesthetic: 'Simple clean girl', prop: 'todo_list_pen' },
    { label: 'Fitness & Meal Planner', value: 'fitness_meal_planner', outfit: 'a sports bra, matching leggings, and sneakers', aesthetic: 'Gymcore', prop: 'dumbbell_smoothie' },
    { label: '75-Day Challenge Journal', value: 'challenge_75_day_journal', outfit: 'a cropped tee, biker shorts, and a fitness band', aesthetic: 'Athletic motivation', prop: 'jump_rope_stopwatch' },
    { label: 'Mood Tracker Journal', value: 'mood_tracker_journal', outfit: 'a gradient hoodie, pastel nails, and sneakers', aesthetic: 'Vibrant pastelcore', prop: 'journal_diffuser' },
    { label: 'Dream Journal', value: 'dream_journal', outfit: 'satin pajamas, a moon necklace, and slippers', aesthetic: 'Dreamy celestial vibe', prop: 'journal_diffuser' },
  ],
  'SPIRITUAL & MANIFESTATION': [
    { label: 'Law of Attraction / Manifestation Journal', value: 'manifestation_journal', outfit: 'a boho kimono, layered crystals, and soft pants', aesthetic: 'Manifestation boho', prop: 'crystal_palo_santo' },
    { label: 'Tarot Journal', value: 'tarot_journal', outfit: 'a velvet top, moon pendant, and a long skirt', aesthetic: 'Mystic witchy', prop: 'crystal_palo_santo' },
    { label: 'Vision Board Planner', value: 'vision_board_planner', outfit: 'a graphic tee that says "Dream Big", a jean jacket, and sneakers', aesthetic: 'Creative dreamer vibe', prop: 'journal_diffuser' },
  ],
  'LIFE & FAMILY': [
    { label: 'Ultimate Mum Planner', value: 'mum_planner', outfit: 'comfy jeans, a cozy sweater, and sneakers', aesthetic: 'Casual mom chic', prop: 'calendar_pen' },
    { label: 'Baby Book Template', value: 'baby_book', outfit: 'a pastel knit top, maxi skirt, in soft colors', aesthetic: 'Gentle nurturing', prop: 'baby_bottle_diaper_bag' },
    { label: 'Wedding / Bridal Planner', value: 'wedding_planner', outfit: 'a white dress with lace details and pearl jewelry', aesthetic: 'Romantic elegance', prop: 'ring_box_planner' },
    { label: 'Thanksgiving Planner', value: 'thanksgiving_planner', outfit: 'a rust sweater, corduroy skirt, and ankle boots', aesthetic: 'Warm autumn cozy', prop: 'recipe_book_spoon' },
    { label: 'Pet Planner', value: 'pet_planner', outfit: 'a paw print sweatshirt, joggers, and sneakers', aesthetic: 'Cute cozy pet lover', prop: 'notebook_highlighter' },
  ],
  'TRAVEL & LIFESTYLE': [
    { label: 'Travel Planner', value: 'travel_planner', outfit: 'a linen two-piece set, a wide hat, and a crossbody bag', aesthetic: 'Jetsetter chic', prop: 'suitcase_passport' },
    { label: 'Dream Life Planner', value: 'dream_life_planner', outfit: 'a flowing white dress, sandals, and minimal jewelry', aesthetic: 'Boho dreamcore', prop: 'journal_diffuser' },
  ],
  'MONEY & BUSINESS TRACKING': [
    { label: 'Budget / Finance Planner', value: 'budget_planner', outfit: 'a business casual look, smart watch, and glasses', aesthetic: 'Organized pro aesthetic', prop: 'calculator_dollar_bills' },
    { label: 'Small Business / Branding Planner', value: 'small_business_branding_planner', outfit: 'a pink blazer, heels, with an iPad in hand', aesthetic: 'Entrepreneur glam', prop: 'business_cards_pen' },
  ],
  'FAITH & MINDFULNESS': [
    { label: 'Bible Study / Gratitude Journal', value: 'bible_study_journal', outfit: 'a flowy neutral dress, scarf, and sandals', aesthetic: 'Calm spiritual', prop: 'bible_prayer_journal' },
    { label: 'Wellness & Self-Care Inserts', value: 'wellness_inserts', outfit: 'a light cotton robe, slipper socks, with a journal and pen', aesthetic: 'Minimal zen', prop: 'journal_diffuser' },
    { label: 'Gratitude Journal', value: 'gratitude_journal', outfit: 'a knit sweater, midi skirt, in warm tones', aesthetic: 'Calm & thankful aesthetic', prop: 'gratitude_jar_pen' },
  ],
};

export const PLANNER_COLOR_PALETTES: { [key: string]: { [key: string]: string[] } } = {
  'PRODUCTIVITY & ORGANIZATION': {
    main: ['Blush Pink #F8D7DA', 'Mint #C8E6C9', 'Lavender #E6E6FA', 'Ivory #FFF8E7', 'Soft Gray #D3D3D3', 'Gold #D4AF37'],
    winter: ['Cream #F9F6EE', 'Taupe #B2A89F', 'Dusty Rose #D6A5A5', 'Silver #C0C0C0'],
    spring: ['Peach #FFDAB9', 'Mint #B8E3C0', 'Lavender #E6E6FA', 'Sky Blue #B0E0E6'],
    summer: ['Coral #F88379', 'Pastel Teal #B2DFDB', 'Sand #F4E7C2'],
    autumn: ['Rust #B7410E', 'Caramel #C68E17', 'Olive #708238', 'Mustard #E1AD01'],
  },
  'READING & STUDY': {
    main: ['Dusty Rose #DCAE96', 'Sage Green #A8BCA1', 'Cream #FFF5E1', 'Soft Brown #C4A484', 'Powder Blue #B0C4DE'],
    winter: ['Burgundy #800020', 'Navy #001F3F', 'Cream #FAF3E0'],
    spring: ['Pale Pink #F4C2C2', 'Lemon #FFFACD', 'Lilac #E3BEE3'],
    summer: ['Sky Blue #87CEEB', 'Ivory #FFFFF0', 'Tan #D2B48C'],
    autumn: ['Amber #FFBF00', 'Olive #808000', 'Burnt Orange #CC5500'],
  },
  'BUSINESS & CONTENT CREATION': {
    main: ['Blush #FADADD', 'Ivory #FFF8E7', 'Beige #F5F5DC', 'Gold #D4AF37', 'Soft Gray #C0C0C0', 'Black #000000'],
    winter: ['Charcoal #36454F', 'Silver #C0C0C0', 'Nude #EADAC1'],
    spring: ['Mint #98FF98', 'Coral #FF7F50', 'Ivory #FFFFF0'],
    summer: ['Peach #FFE5B4', 'Beige #EEDC82', 'Gold #FFD700'],
    autumn: ['Mauve #E0B0FF', 'Cocoa #7B3F00', 'Dusty Rose #C9A9A6'],
  },
  'SELF-CARE, HEALTH & WELLNESS': {
    main: ['Lavender #E6E6FA', 'Blush #FADADD', 'Sage #C1CFA1', 'Soft Aqua #B2DFDB', 'White #FFFFFF', 'Pale Gold #E6BE8A'],
    winter: ['Lilac #B666D2', 'Icy Blue #B0E0E6', 'Pearl #F8F6F0', 'Silver #C0C0C0'],
    spring: ['Mint #C8E6C9', 'Lemon #FFFACD', 'White #FFFFFF'],
    summer: ['Coral #F88379', 'Sky Blue #87CEEB', 'Cream #FFFDD0'],
    autumn: ['Terracotta #E2725B', 'Mauve #E0B0FF', 'Olive #708238'],
  },
  'SPIRITUAL & MANIFESTATION': {
    main: ['Lilac #C8A2C8', 'Celestial Blue #6CB4EE', 'Gold #FFD700', 'Silver #C0C0C0', 'Midnight Navy #191970', 'Rose Quartz #F7CAC9'],
    winter: ['Deep Violet #9400D3', 'Indigo #4B0082', 'Silver #C0C0C0'],
    spring: ['Soft Lavender #E6E6FA', 'Pale Yellow #FFFACD', 'Gold #FFD700'],
    summer: ['Pastel Purple #D8BFD8', 'White #FFFFFF', 'Aqua #00FFFF'],
    autumn: ['Plum #8E4585', 'Bronze #CD7F32', 'Copper #B87333'],
  },
  'LIFE & FAMILY': {
    main: ['Baby Pink #FFC0CB', 'Mint #BDFCC9', 'Peach #FFDAB9', 'Cream #FFFDD0', 'Sky Blue #87CEEB', 'Lavender #E6E6FA'],
    winter: ['Powder Blue #B0E0E6', 'Gray #D3D3D3', 'Soft Pink #F4C2C2'],
    spring: ['Peach #FFDAB9', 'Mint #98FF98', 'Lilac #E3BEE3'],
    summer: ['Coral #FF7F50', 'Ivory #FFFFF0', 'Aqua #00FFFF'],
    autumn: ['Beige #F5F5DC', 'Brown #8B4513', 'Moss #8A9A5B'],
  },
  'TRAVEL & LIFESTYLE': {
    main: ['Sand Beige #F4E7C2', 'Turquoise #40E0D0', 'Coral #FF7F50', 'Sky Blue #87CEEB', 'Golden Yellow #FFD700'],
    winter: ['Navy #001F3F', 'Icy Teal #AEEEEE', 'Silver #C0C0C0'],
    spring: ['Mint #98FF98', 'Coral #F88379', 'Blush #FADADD'],
    summer: ['Sunset Orange #FD5E53', 'Ocean Blue #1E90FF', 'Sand #F4E7C2'],
    autumn: ['Terracotta #E2725B', 'Mustard #E1AD01', 'Olive #708238'],
  },
  'MONEY & BUSINESS TRACKING': {
    main: ['Beige #F5F5DC', 'Ivory #FFF8E7', 'Soft Mint #B8E3C0', 'Gray #D3D3D3', 'Gold #D4AF37', 'White #FFFFFF'],
    winter: ['Charcoal #36454F', 'Frost Blue #B0E0E6', 'Pearl #F8F6F0'],
    spring: ['Mint #98FF98', 'Blush #F4C2C2', 'Gold #FFD700'],
    summer: ['Beige #EEDC82', 'Coral #FF7F50', 'Sage #A8BCA1'],
    autumn: ['Camel #C19A6B', 'Olive #708238', 'Warm Gray #BEBEBE'],
  },
   'FAITH & MINDFULNESS': {
    main: ['Lavender #E6E6FA', 'Blush #FADADD', 'Sage #C1CFA1', 'Soft Aqua #B2DFDB', 'White #FFFFFF', 'Pale Gold #E6BE8A'],
    winter: ['Lilac #B666D2', 'Icy Blue #B0E0E6', 'Pearl #F8F6F0', 'Silver #C0C0C0'],
    spring: ['Mint #C8E6C9', 'Lemon #FFFACD', 'White #FFFFFF'],
    summer: ['Coral #F88379', 'Sky Blue #87CEEB', 'Cream #FFFDD0'],
    autumn: ['Terracotta #E2725B', 'Mauve #E0B0FF', 'Olive #708238'],
  }
};


export const WORD_BANK: { [K in keyof FormData]?: string[] } = {
  outfitCategory: ['Detailed Outfit', 'Indian Outfit', 'Formal Gown', 'Themed Costume', 'Winter Wear', 'Chic Winter Outfit', 'Chic Street Style', 'Autumn Wear', 'Chic Autumn Outfit', 'Summer Outfit', 'Christmas Outfit', 'Valentines Outfit', 'Business Chic Outfit', 'Elegant Professional Style', 'Luxe & Chic Style', 'Planner Outfit'],
  skinTone: ['porcelain', 'ivory', 'alabaster', 'pearl white', 'snow white', 'cream', 'fair-skinned', 'pale rose', 'milky white', 'moonlight pale', 'light peach', 'soft pink', 'peachy cream', 'vanilla', 'light beige', 'champagne', 'light sand', 'pale gold', 'light honey', 'soft yellow', 'warm beige', 'light olive', 'peachy beige', 'golden beige', 'warm sand', 'light caramel', 'honey wheat', 'warm ivory', 'light bronze', 'golden cream', 'golden tan', 'warm tan', 'medium beige', 'caramel', 'honey brown', 'medium olive', 'warm bronze', 'golden brown', 'amber', 'medium sand', 'toffee', 'butterscotch', 'deep caramel', 'rich bronze', 'warm copper', 'medium brown', 'chestnut', 'mahogany', 'deep olive', 'coffee brown', 'cocoa', 'mocha', 'cinnamon', 'russet', 'deep brown', 'dark chocolate', 'espresso', 'dark bronze', 'deep copper', 'dark caramel', 'burnt sienna', 'dark amber', 'deep mahogany', 'rich cocoa', 'dark mocha', 'deep chestnut', 'rich ebony', 'deep ebony', 'dark ebony', 'midnight brown', 'obsidian', 'onyx', 'jet black', 'deep espresso', 'rich chocolate', 'dark coffee', 'blackberry', 'deep umber', 'cool ivory', 'cool beige', 'cool sand', 'cool brown', 'ash brown', 'cool olive', 'cool bronze', 'cool ebony', 'steel gray undertone', 'cool chocolate', 'warm ivory', 'warm cream', 'warm peach', 'warm honey', 'warm caramel', 'warm mahogany', 'warm ebony', 'golden undertone', 'copper undertone', 'red undertone', 'neutral ivory', 'neutral beige', 'neutral tan', 'neutral brown', 'neutral olive', 'neutral bronze', 'neutral ebony', 'balanced undertone', 'true beige', 'natural brown', 'golden goddess', 'bronze beauty', 'caramel queen', 'chocolate princess', 'ebony empress', 'honey glow', 'sun-kissed', 'radiant bronze', 'luminous brown', 'glowing ebony', 'moonlit silver', 'golden shimmer', 'rose gold glow', 'pearl luminescence', 'bronze metallic', 'copper shine', 'ethereal glow', 'celestial radiance', 'divine luminosity', 'angelic shimmer'],
  ethnicity: ['European', 'East Asian', 'South Asian', 'Indian', 'Latina', 'Middle Eastern', 'African', 'African American', 'Pacific Islander', 'Native American', 'Mixed heritage'],
  age: ['18', '20', '22', '25', '28', '30', '35', '40', '45', '50', '55', '60'],
  lipColor: ['none', 'glossy pink', 'bubblegum pink', 'hot pink', 'cotton candy pink', 'rose pink', 'dusty rose', 'blush pink', 'coral pink', 'magenta pink', 'fuchsia pink', 'baby pink', 'flamingo pink', 'watermelon pink', 'carnation pink', 'ballet pink', 'nude rose', 'nude beige', 'nude peach', 'nude brown', 'nude mauve', 'nude coral', 'nude pink', 'nude caramel', 'nude honey', 'nude mocha', 'nude vanilla', 'nude champagne', 'nude taupe', 'nude sand', 'nude cream', 'cherry red', 'ruby red', 'crimson red', 'scarlet red', 'fire engine red', 'blood red', 'wine red', 'burgundy red', 'brick red', 'tomato red', 'strawberry red', 'candy apple red', 'valentine red', 'classic red', 'true red', 'coral shimmer', 'coral crush', 'living coral', 'peach coral', 'salmon coral', 'orange coral', 'tangerine', 'papaya', 'cantaloupe', 'apricot', 'mandarin', 'sunset orange', 'burnt orange', 'copper orange', 'pumpkin spice', 'peach cream', 'peach bellini', 'peach fuzz', 'peach sorbet', 'peach nectar', 'peach blossom', 'peach melba', 'peach parfait', 'peach cobbler', 'peach glow', 'soft peach', 'warm peach', 'golden peach', 'peachy keen', 'peach dream', 'berry gloss', 'strawberry', 'raspberry', 'blackberry', 'blueberry', 'cranberry', 'mulberry', 'boysenberry', 'elderberry', 'mixed berry', 'berry burst', 'berry crush', 'wild berry', 'berry smoothie', 'berry stain', 'plum', 'deep plum', 'purple plum', 'eggplant', 'grape', 'lavender', 'lilac', 'violet', 'amethyst', 'orchid', 'mauve', 'periwinkle', 'royal purple', 'deep purple', 'mystic purple', 'chocolate brown', 'coffee brown', 'mocha brown', 'espresso brown', 'caramel brown', 'toffee brown', 'cinnamon brown', 'chestnut brown', 'mahogany brown', 'cocoa brown', 'bronze brown', 'copper brown', 'russet brown', 'amber brown', 'honey brown', 'rose gold shimmer', 'gold shimmer', 'bronze shimmer', 'copper shimmer', 'silver shimmer', 'pearl shimmer', 'champagne shimmer', 'platinum shimmer', 'metallic pink', 'metallic red', 'metallic purple', 'holographic shimmer', 'iridescent gloss', 'prismatic shine', 'diamond dust', 'high gloss clear', 'mirror gloss', 'wet look gloss', 'vinyl gloss', 'lacquer finish', 'glass finish', 'liquid gloss', 'ultra glossy', 'crystal gloss', 'diamond gloss', 'patent leather', 'candy gloss', 'jelly gloss', 'glazed finish', 'porcelain gloss', 'matte pink', 'matte red', 'matte nude', 'matte berry', 'matte coral', 'matte brown', 'matte purple', 'matte orange', 'velvet matte', 'suede matte', 'powder matte', 'soft matte', 'liquid matte', 'ultra matte', 'flat matte', 'electric blue', 'neon green', 'neon yellow', 'neon orange', 'neon pink', 'electric purple', 'cyber blue', 'alien green', 'galaxy purple', 'cosmic blue', 'rainbow ombre', 'color changing', 'temperature sensitive', 'glow in the dark', 'blacklight reactive'],
  eyeColor: ['none', 'sparkling brown', 'dark chocolate brown', 'warm hazel brown', 'honey brown', 'amber brown', 'mahogany brown', 'coffee brown', 'chestnut brown', 'sapphire blue', 'ocean blue', 'sky blue', 'steel blue', 'ice blue', 'navy blue', 'powder blue', 'cornflower blue', 'emerald green', 'forest green', 'jade green', 'olive green', 'mint green', 'sea green', 'moss green', 'sage green', 'silver gray', 'storm gray', 'slate gray', 'pearl gray', 'charcoal gray', 'smoky gray', 'golden amber', 'honey amber', 'copper amber', 'bronze amber', 'green hazel', 'brown hazel', 'golden hazel', 'violet purple', 'lavender purple', 'amethyst purple', 'royal purple', 'plum purple', 'lilac purple', 'deep purple', 'orchid purple', 'rose pink', 'magenta pink', 'hot pink', 'bubblegum pink', 'coral pink', 'blush pink', 'ruby red', 'crimson red', 'scarlet red', 'cherry red', 'wine red', 'blood red', 'sunshine yellow', 'lemon yellow', 'golden yellow', 'topaz gold', 'citrine gold', 'electric blue', 'neon green', 'electric purple', 'neon pink', 'electric teal', 'neon yellow', 'metallic silver', 'chrome silver', 'rose gold', 'copper bronze', 'platinum silver', 'holographic rainbow', 'iridescent blue', 'prismatic silver', 'opal shimmer', 'aurora borealis', 'galaxy swirl', 'starlight silver', 'moonbeam white', 'cosmic purple', 'nebula blue', 'crystal clear', 'diamond white', 'fairy dust gold', 'sunset orange', 'turquoise teal', 'aquamarine blue', 'peridot green', 'tanzanite blue', 'morganite pink', 'blue and green heterochromia', 'brown and blue heterochromia', 'purple and gold heterochromia', 'silver and violet heterochromia'],
  eyelinerStyle: ['none', 'soft winged liner', 'thin elegant liner', 'subtle cat eye', 'classic eyeliner', 'soft brown liner', 'delicate wing', 'natural definition', 'soft smoky liner'],
  eyeshadowColors: ['none', 'soft brown', 'warm bronze', 'champagne gold', 'rose gold', 'copper shimmer', 'gold and brown duo chrome', 'warm brown and rose gold', 'taupe blend', 'natural looking beige', 'nude pink', 'peachy coral', 'holographic pink', 'cotton candy pink', 'dusty rose', 'magenta pop', 'blush pink', 'hot pink glitter', 'rose quartz', 'bubblegum shimmer', 'shimmering gold', 'liquid gold', 'antique gold', 'bronze goddess', 'metallic copper', 'golden honey', 'amber glow', 'molten gold', 'electric blue', 'sapphire blue', 'ocean blue', 'teal shimmer', 'turquoise pop', 'navy smoke', 'ice blue', 'aqua marine', 'galaxy purple', 'lavender dream', 'soft lavender', 'violet shimmer', 'plum smoke', 'amethyst glow', 'lilac frost', 'deep purple', 'orchid shine', 'emerald green', 'forest green', 'mint green', 'sage green', 'olive shimmer', 'jade glow', 'seafoam green', 'lime pop', 'sunset orange', 'coral crush', 'peach glow', 'tangerine pop', 'burnt orange', 'apricot shimmer', 'papaya orange', 'mandarin dream', 'cherry red', 'burgundy smoke', 'wine shimmer', 'cranberry pop', 'ruby glow', 'strawberry pink', 'raspberry shimmer', 'berry blend', 'sunshine yellow', 'lemon pop', 'golden yellow', 'honey glow', 'butter yellow', 'canary shimmer', 'citrine glow', 'marigold pop', 'rainbow chrome', 'holographic silver', 'prismatic rainbow', 'aurora borealis', 'oil slick', 'galaxy swirl', 'cosmic shimmer', 'diamond dust', 'pearl iridescent', 'opal glow', 'smoky black', 'smokey gray', 'charcoal smoke', 'silver smoke', 'gunmetal gray', 'storm cloud', 'midnight black', 'graphite shimmer', 'steel gray', 'neon pink', 'electric purple', 'neon green', 'electric yellow', 'neon orange', 'cyber blue', 'electric coral', 'neon lime', 'sunset gradient', 'ocean waves', 'forest mist', 'cotton candy clouds', 'golden hour', 'midnight galaxy', 'tropical paradise', 'autumn leaves', 'spring bloom', 'winter frost', 'matte nude', 'matte brown', 'matte pink', 'matte purple', 'matte coral', 'matte berry', 'matte bronze', 'matte black', 'gold glitter', 'silver glitter', 'rose gold glitter', 'rainbow glitter', 'chunky glitter', 'fine glitter', 'holographic glitter', 'crystal sparkle'],
  nailStyle: ['none', 'manicured nude nails', 'classic french manicure', 'glossy red painted nails', 'sparkling glitter nails', 'pastel pink polished nails', 'long stiletto nails', 'short squared nails', 'almond shaped nails with chrome finish', 'matte black nails', 'delicate baby boomer nails', 'intricate nail art'],
  eyeType: ['none', 'eye glasses', 'classic sunglasses', 'aviator sunglasses', 'retro sunglasses'],
  frameShape: ['round', 'squared', 'cat eye', 'oval', 'geometric', 'rimless'],
  frameColor: ['black', 'tortoise shell', 'golden', 'silver', 'red', 'clear', 'blue'],
  hairColor: ['jet black', 'dark brown', 'chocolate brown', 'chestnut brown', 'auburn brown', 'honey brown', 'caramel brown', 'light brown', 'ash brown', 'copper red', 'burgundy red', 'cherry red', 'strawberry blonde', 'dirty blonde', 'honey blonde', 'golden blonde', 'ash blonde', 'platinum blonde', 'white blonde', 'silver gray', 'charcoal gray', 'salt and pepper', 'cotton candy pink', 'bubblegum pink', 'hot pink', 'magenta pink', 'rose pink', 'coral pink', 'pastel pink', 'neon pink', 'lavender purple', 'violet purple', 'royal purple', 'deep purple', 'plum purple', 'amethyst purple', 'lilac purple', 'periwinkle purple', 'sky blue', 'ocean blue', 'navy blue', 'electric blue', 'teal blue', 'turquoise blue', 'powder blue', 'midnight blue', 'mint green', 'forest green', 'emerald green', 'lime green', 'sage green', 'seafoam green', 'neon green', 'olive green', 'rose gold', 'champagne gold', 'bronze gold', 'copper gold', 'metallic silver', 'chrome silver', 'pearl white', 'holographic silver', 'iridescent white', 'rainbow ombre', 'sunset ombre', 'ocean ombre', 'galaxy ombre', 'fire ombre', 'cotton candy ombre', 'mermaid ombre', 'unicorn ombre', 'pastel rainbow', 'neon rainbow', 'sunshine yellow', 'lemon yellow', 'golden yellow', 'neon yellow', 'tangerine orange', 'peach orange', 'coral orange', 'sunset orange', 'neon orange', 'galaxy swirl', 'stardust shimmer', 'aurora borealis', 'cosmic nebula', 'crystal prism', 'moonbeam silver', 'fairy dust', 'dragon fire', 'phoenix flame', 'mermaid scales', 'unicorn magic', 'witch\'s brew', 'raven black', 'midnight black', 'blood red', 'vampire red', 'gothic purple', 'shadow gray', 'storm cloud', 'electric violet', 'pastel peach', 'pastel coral', 'pastel lavender', 'pastel mint', 'pastel yellow', 'pastel blue', 'pastel purple', 'pastel green'],
  hairDescription: ['long flowing', 'twin pigtails', 'high ponytail', 'space buns', 'curly voluminous', 'straight with bangs', 'braided crown', 'messy bun', 'side swept', 'bob cut', 'pixie cut', 'beach waves', 'french braids', 'fishtail braid', 'half up half down', 'top knot', 'loose curls', 'straight sleek', 'asymmetrical cut', 'layered shag', 'victory rolls', 'bubble ponytail', 'dutch braids', 'crown braid', 'waterfall braid', 'twisted updo', 'finger waves', 'afro puffs', 'cornrows', 'box braids', 'locs', 'twist out', 'bantu knots', 'hime cut', 'wolf cut', 'curtain bangs', 'micro bangs', 'feathered layers', 'razor cut', 'undercut', 'mohawk', 'faux hawk', 'buzz cut', 'crew cut', 'pompadour', 'quiff', 'slicked back', 'man bun', 'fade cut', 'taper cut', 'textured crop', 'spiky', 'emo fringe', 'scene hair', 'gothic lolita curls', 'anime spikes', 'magical girl twintails', 'princess waves', 'fairy tale braids', 'cyberpunk mohawk', 'steampunk updo', 'vintage pin curls', 'retro beehive', '1920s finger waves', '1950s victory rolls', '1960s bouffant', '1970s feathered', '1980s big hair', '1990s face framing layers', '2000s chunky highlights', 'holographic flowing', 'galaxy swirls', 'rainbow cascade', 'crystal spikes', 'ethereal wisps', 'mermaid waves', 'unicorn mane', 'dragon scales texture', 'phoenix feathers', 'stardust curls'],
  hairHighlights: ['none', 'holographic silver', 'neon pink streaks', 'glittery gold', 'rainbow prism', 'electric blue tips', 'pearl white'],
  hairAccessory: ['none', 'sparkly hair clips', 'pearl hair pins', 'a large satin bow', 'a velvet headband', 'a delicate floral hair comb', 'rhinestone barrettes', 'a silk scarf tied in her hair', 'glittery hair pins', 'a beaded headband', 'a celestial-themed hair charm', 'small decorative flowers tucked in her hair'],
  outfitStyle: ['glamorous party dress', 'cocktail party outfit', 'red carpet gown', 'prom queen dress', 'ballroom gown', 'evening wear ensemble', 'gala dinner attire', 'awards show outfit', 'celebrity style dress', 'VIP lounge outfit', 'trendy streetwear', 'y2k street wear', 'casual chic outfit', 'modern chic outfit', 'urban fashion look', 'hipster style ensemble', 'boho chic outfit', 'indie fashion look', 'minimalist modern wear', 'athleisure outfit', 'weekend casual look', 'coffee shop chic', 'magical girl costume', 'fairy princess dress', 'anime cosplay outfit', 'fantasy warrior costume', 'mermaid inspired dress', 'unicorn themed outfit', 'dragon queen costume', 'celestial goddess dress', 'witch academy uniform', 'superhero costume', 'punk rock outfit', 'gothic lolita dress', 'emo style outfit', 'grunge fashion look', 'rockabilly dress', 'steampunk ensemble', 'cyberpunk outfit', 'vampire gothic dress', 'dark academia outfit', 'alternative fashion look', 'kawaii lolita dress', 'kawaii outfit', 'harajuku fashion outfit', 'decora kei style', 'fairy kei outfit', 'sweet lolita dress', 'classic lolita outfit', 'visual kei costume', 'maid cafe uniform', 'school uniform style', 'kimono inspired dress', 'futuristic cyber wear', 'space age outfit', 'holographic fashion', 'neon cyber dress', 'robot girl costume', 'alien princess dress', 'matrix style outfit', 'techno rave wear', 'digital avatar outfit', 'virtual reality costume', '1950s pin-up dress', '1960s mod outfit', '1970s disco dress', '1980s power suit', '1990s grunge look', '2000s y2k outfit', 'vintage hollywood glam', 'retro pinup style', 'art deco inspired dress', 'flapper girl costume', 'business professional', 'official business attire', 'office chic outfit', 'power suit ensemble', 'corporate fashion', 'executive style dress', 'conference outfit', 'interview attire', 'boardroom fashion', 'professional casual', 'smart business look', 'summer festival outfit', 'winter wonderland dress', 'spring garden party', 'autumn harvest look', 'christmas party dress', 'Christmas matching pajamas', 'halloween costume', 'valentine\'s day outfit', 'new year\'s eve dress', 'beach vacation wear', 'ski resort fashion', 'traditional cultural dress', 'festival celebration outfit', 'ceremonial costume', 'ethnic inspired fashion', 'cultural fusion outfit', 'traditional wedding dress', 'folk costume style', 'heritage fashion look', 'cultural celebration wear', 'traditional dance costume', 'athletic wear outfit', 'casual athletic wear', 'sporty chic outfit', 'yoga fashion look', 'gym chic ensemble', 'sports luxe outfit', 'dance practice wear', 'cheerleader uniform', 'tennis outfit', 'swimming costume', 'running gear look', 'fitness fashion outfit', 'avant-garde fashion', 'experimental outfit', 'artistic expression wear', 'conceptual fashion look', 'runway model outfit', 'fashion week ensemble', 'designer showcase dress', 'haute couture outfit', 'fashion editorial look', 'creative director style', 'Minimal Boss Babe', 'Soft Girl Cozy', 'Manifestation Boho', 'Academic Preppy', 'Serene Faithcore', 'Entrepreneur Chic', 'Wellness Glow', 'Creative Dreamer', 'Cozy Autumncore', 'Romantic Bridal', 'Jetsetter Traveler'],
  outfitColor: ['none', 'red', 'blue', 'green', 'yellow', 'pink', 'purple', 'orange', 'black', 'white', 'gray', 'silver', 'gold', 'rose gold', 'champagne', 'ivory', 'cream', 'beige', 'brown', 'navy', 'royal blue', 'sky blue', 'baby blue', 'teal', 'turquoise', 'emerald green', 'lime green', 'forest green', 'olive green', 'mint green', 'maroon', 'burgundy', 'scarlet', 'crimson', 'ruby', 'fuchsia', 'magenta', 'hot pink', 'baby pink', 'lavender', 'violet', 'plum', 'lilac', 'periwinkle', 'indigo', 'coral', 'peach', 'apricot', 'tangerine', 'burnt orange', 'mustard yellow', 'lemon yellow', 'gold metallic', 'silver metallic', 'copper metallic', 'bronze metallic', 'holographic', 'iridescent', 'pastel pink', 'pastel blue', 'pastel green', 'pastel purple', 'pastel yellow'],
  topDescription: ['none', 'sparkly crop top', 'glittery crop top', 'metallic crop top', 'sequined crop top', 'holographic crop top', 'mesh crop top', 'lace crop top', 'velvet crop top', 'satin crop top', 'rhinestone crop top', 'bandeau crop top', 'tube crop top', 'wrap crop top', 'tie-front crop top', 'cut-out crop top', 'backless crop top', 'strappy crop top', 'caged crop top', 'sports bra style top', 'bralette top', 'off-shoulder blouse', 'cold shoulder blouse', 'one shoulder blouse', 'peasant blouse', 'peplum blouse', 'wrap blouse', 'tie-neck blouse', 'bow-tie blouse', 'ruffle blouse', 'lace blouse', 'sheer blouse', 'silk blouse', 'chiffon blouse', 'satin blouse', 'button-up shirt', 'oversized shirt', 'fitted shirt', 'cropped shirt', 'tied shirt', 'graphic tee', 'ruffled corset', 'lace-up corset', 'satin corset', 'velvet corset', 'leather corset', 'brocade corset', 'embroidered corset', 'rhinestone corset', 'steampunk corset', 'gothic corset', 'vintage corset', 'overbust corset', 'underbust corset', 'waist training corset', 'bustier top', 'strapless bustier', 'push-up bustier', 'sequined bustier', 'metallic bustier', 'embellished bustier', 'silk corset', 'taffeta corset', 'organza corset', 'tulle corset', 'chiffon corset', 'duchess satin corset', 'mikado corset', 'crepe corset', 'charmeuse corset', 'dupioni silk corset', 'jacquard corset', 'damask corset', 'brocatelle corset', 'tapestry corset', 'chenille corset', 'moire corset', 'faille corset', 'grosgrain corset', 'ottoman corset', 'bengaline corset', 'peau de soie corset', 'shantung corset', 'raw silk corset', 'habotai corset', 'georgette corset', 'crepe de chine corset', 'point d\'esprit corset', 'swiss dot corset', 'eyelet corset', 'broderie anglaise corset', 'cutwork corset', 'battenberg lace corset', 'venetian lace corset', 'chantilly lace corset', 'alencon lace corset', 'guipure lace corset', 're-embroidered lace corset', 'corded lace corset', 'scalloped lace corset', 'eyelash lace corset', 'floral lace corset', 'geometric lace corset', 'vintage lace corset', 'antique lace corset', 'heirloom lace corset', 'hand-tatted lace corset', 'bobbin lace corset', 'needle lace corset', 'filet lace corset', 'irish crochet corset', 'macrame corset', 'beaded corset', 'pearl beaded corset', 'crystal beaded corset', 'seed bead corset', 'bugle bead corset', 'sequin and bead corset', 'hand-beaded corset', 'vintage beaded corset', 'art deco beaded corset', 'flapper beaded corset', '1920s beaded corset', 'gatsby beaded corset', 'charleston beaded corset', 'prohibition era corset', 'roaring twenties corset', 'jazz age corset', 'speakeasy corset', 'cabaret corset', 'burlesque corset', 'showgirl corset', 'cancan corset', 'moulin rouge corset', 'parisian corset', 'french maid corset', 'victorian corset', 'edwardian corset', 'belle epoque corset', 'gibson girl corset', 's-curve corset', 'hourglass corset', 'tight-lacing corset', 'stays corset', 'bodice corset', 'basque corset', 'waspie corset', 'cincher corset', 'girdle corset', 'longline corset', 'shortline corset', 'mini corset', 'cropped corset', 'high-low corset', 'asymmetrical corset', 'wrap corset', 'halter corset', 'strapless corset', 'off-shoulder corset', 'one-shoulder corset', 'cold-shoulder corset', 'cap sleeve corset', 'short sleeve corset', 'long sleeve corset', 'bell sleeve corset', 'bishop sleeve corset', 'puff sleeve corset', 'juliet sleeve corset', 'renaissance sleeve corset', 'medieval corset', 'renaissance corset', 'baroque corset', 'rococo corset', 'regency corset', 'empire corset', 'romantic corset', 'crinoline corset', 'bustle corset', 'art nouveau corset', 'art deco corset', 'modernist corset', 'minimalist corset', 'maximalist corset', 'avant-garde corset', 'conceptual corset', 'architectural corset', 'sculptural corset', 'geometric corset', 'abstract corset', 'surreal corset', 'fantasy corset', 'fairy tale corset', 'princess corset', 'queen corset', 'empress corset', 'royal corset', 'noble corset', 'aristocratic corset', 'regal corset', 'majestic corset', 'imperial corset', 'ceremonial corset', 'formal corset', 'evening corset', 'cocktail corset', 'party corset', 'gala corset', 'red carpet corset', 'awards show corset', 'premiere corset', 'opening night corset', 'black tie corset', 'white tie corset', 'diplomatic corset', 'state dinner corset', 'inauguration corset', 'coronation corset', 'wedding corset', 'bridal corset', 'engagement corset', 'anniversary corset', 'valentine corset', 'romantic corset', 'date night corset', 'honeymoon corset', 'boudoir corset', 'intimate corset', 'lingerie corset', 'undergarment corset', 'foundation corset', 'shapewear corset', 'body shaping corset', 'figure enhancing corset', 'curve creating corset', 'silhouette defining corset', 'waist cinching corset', 'bust enhancing corset', 'push-up corset', 'lift and separate corset', 'cleavage enhancing corset', 'décolletage corset', 'plunging corset', 'deep v corset', 'sweetheart corset', 'heart-shaped corset', 'scalloped corset', 'curved corset', 'contoured corset', 'fitted corset', 'tailored corset', 'custom corset', 'bespoke corset', 'made-to-measure corset', 'haute couture corset', 'designer corset', 'luxury corset', 'premium corset', 'high-end corset', 'exclusive corset', 'limited edition corset', 'collector\'s corset', 'museum quality corset', 'archival corset', 'historical corset', 'period corset', 'authentic corset', 'reproduction corset', 'replica corset', 'inspired corset', 'themed corset', 'costume corset', 'theatrical corset', 'stage corset', 'performance corset', 'dance corset', 'ballet corset', 'opera corset', 'concert corset', 'recital corset', 'competition corset', 'championship corset', 'tournament corset', 'pageant corset', 'beauty queen corset', 'miss universe corset', 'miss world corset', 'runway corset', 'catwalk corset', 'fashion week corset', 'paris fashion corset', 'milan fashion corset', 'new york fashion corset', 'london fashion corset', 'tokyo fashion corset', 'international corset', 'global corset', 'worldwide corset', 'universal corset', 'timeless corset', 'classic corset', 'traditional corset', 'conventional corset', 'standard corset', 'regular corset', 'basic corset', 'simple corset', 'plain corset', 'understated corset', 'subtle corset', 'refined corset', 'elegant corset', 'sophisticated corset', 'chic corset', 'stylish corset', 'fashionable corset', 'trendy corset', 'modern corset', 'contemporary corset', 'current corset', 'up-to-date corset', 'cutting-edge corset', 'innovative corset', 'revolutionary corset', 'groundbreaking corset', 'pioneering corset', 'trailblazing corset', 'game-changing corset', 'industry-leading corset', 'market-leading corset', 'best-selling corset', 'top-rated corset', 'award-winning corset', 'prize-winning corset', 'champion corset', 'winning corset', 'victorious corset', 'triumphant corset', 'successful corset', 'popular corset', 'beloved corset', 'favorite corset', 'preferred corset', 'chosen corset', 'selected corset', 'handpicked corset', 'curated corset', 'specially chosen corset', 'carefully selected corset', 'sequined halter', 'backless halter', 'tie halter top', 'beaded halter', 'metallic halter', 'mesh halter top', 'crochet halter', 'fringe halter', 'chain halter', 'jeweled halter', 'cut-out halter', 'high neck halter', 'plunging halter', 'wrap halter', 'bandeau halter', 'silk camisole', 'lace camisole', 'satin camisole', 'mesh camisole', 'embroidered camisole', 'beaded camisole', 'sequined camisole', 'metallic camisole', 'racerback tank', 'muscle tank', 'fitted tank', 'loose tank', 'cropped tank', 'high-low tank', 'asymmetrical tank', 'holographic jacket', 'metallic jacket', 'sequined jacket', 'leather jacket', 'denim jacket', 'bomber jacket', 'cropped jacket', 'oversized jacket', 'fitted blazer', 'oversized blazer', 'cropped blazer', 'double-breasted blazer', 'tuxedo jacket', 'velvet blazer', 'satin blazer', 'brocade jacket', 'embroidered jacket', 'fringe jacket', 'fur jacket', 'faux fur jacket', 'cropped sweater', 'oversized sweater', 'fitted sweater', 'off-shoulder sweater', 'turtleneck sweater', 'cowl neck sweater', 'v-neck sweater', 'cardigan', 'cropped cardigan', 'long cardigan', 'wrap cardigan', 'button-up cardigan', 'cable knit sweater', 'chunky knit sweater', 'fine knit sweater', 'cashmere sweater', 'mohair sweater', 'angora sweater', 'alpaca sweater', 'wool sweater', 'mesh overlay top', 'fishnet top', 'sheer mesh top', 'metallic mesh top', 'glittery mesh top', 'holographic mesh top', 'chain mesh top', 'beaded mesh top', 'sequined mesh top', 'rhinestone mesh top', 'sheer chiffon top', 'sheer silk top', 'sheer lace top', 'transparent top', 'see-through top', 'bodysuit', 'leotard', 'unitard', 'catsuit top', 'jumpsuit top', 'romper top', 'playsuit top', 'overall top', 'suspender top', 'harness top', 'cage top', 'bondage top', 'fetish top', 'latex top', 'PVC top', 'kimono top', 'cheongsam top', 'qipao top', 'sari blouse', 'choli top', 'hanbok top', 'dirndl top', 'peasant top', 'folk top', 'ethnic top', 'tribal top', 'bohemian top', 'gypsy top', 'hippie top', 'festival top', 'armor top', 'chainmail top', 'scale armor top', 'plate armor top', 'fantasy armor', 'warrior top', 'gladiator top', 'viking top', 'medieval top', 'renaissance top', 'victorian top', 'steampunk top', 'cyberpunk top', 'futuristic top', 'sci-fi top', 'space suit top', 'robot top', 'android top', 'cyborg top', 'alien top', 'sports bra', 'athletic top', 'workout top', 'gym top', 'yoga top', 'pilates top', 'dance top', 'ballet top', 'cheerleader top', 'tennis top', 'golf top', 'running top', 'cycling top', 'swimming top', 'bikini top', '1920s beaded top', '1930s bias cut top', '1940s victory top', '1950s halter top', '1960s mod top', '1970s peasant top', '1980s power top', '1990s grunge top', '2000s y2k top', 'pin-up top', 'rockabilly top', 'vintage band tee', 'retro graphic tee', 'vintage concert tee', 'throwback jersey', 'punk rock top', 'goth top', 'emo top', 'scene top', 'grunge top', 'metal top', 'hardcore top', 'industrial top', 'darkwave top', 'rivethead top', 'cyber goth top', 'visual kei top', 'lolita blouse', 'decora top', 'fairy kei top'],
  bottomDescription: ['none', 'mini skirt with tulle', 'pleated school skirt', 'flowing maxi skirt', 'A-line mini skirt', 'circle skirt', 'pencil skirt', 'wrap skirt', 'tiered ruffle skirt', 'asymmetrical skirt', 'high-low skirt', 'bubble skirt', 'peplum skirt', 'flared skirt', 'trumpet skirt', 'mermaid skirt', 'ballgown skirt', 'tutu skirt', 'layered tulle skirt', 'organza skirt', 'chiffon skirt', 'satin skirt', 'silk skirt', 'velvet skirt', 'lace skirt', 'sequined skirt', 'metallic skirt', 'holographic skirt', 'glittery skirt', 'sparkly skirt', 'rhinestone skirt', 'beaded skirt', 'embroidered skirt', 'printed skirt', 'floral skirt', 'polka dot skirt', 'striped skirt', 'plaid skirt', 't tartan skirt', 'checkered skirt', 'geometric pattern skirt', 'animal print skirt', 'leopard print skirt', 'zebra print skirt', 'snake print skirt', 'high-waisted shorts', 'low-rise shorts', 'mid-rise shorts', 'denim shorts', 'distressed denim shorts', 'ripped denim shorts', 'frayed hem shorts', 'cuffed shorts', 'rolled hem shorts', 'hot pants', 'booty shorts', 'micro shorts', 'boy shorts', 'bermuda shorts', 'cargo shorts', 'athletic shorts', 'running shorts', 'gym shorts', 'bike shorts', 'cycling shorts', 'compression shorts', 'spandex shorts', 'lycra shorts', 'leather shorts', 'faux leather shorts', 'vinyl shorts', 'PVC shorts', 'latex shorts', 'metallic shorts', 'sequined shorts', 'glittery shorts', 'sparkly shorts', 'holographic shorts', 'mesh shorts', 'lace shorts', 'crochet shorts', 'knit shorts', 'cotton shorts', 'linen shorts', 'silk shorts', 'satin shorts', 'chiffon shorts', 'tulle shorts', 'leather pants', 'faux leather pants', 'vinyl pants', 'PVC pants', 'latex pants', 'skinny jeans', 'slim fit jeans', 'straight leg jeans', 'bootcut jeans', 'flare jeans', 'wide leg jeans', 'boyfriend jeans', 'mom jeans', 'high-waisted jeans', 'low-rise jeans', 'mid-rise jeans', 'distressed jeans', 'ripped jeans', 'torn jeans', 'acid wash jeans', 'bleached jeans', 'dark wash jeans', 'light wash jeans', 'black jeans', 'white jeans', 'colored jeans', 'printed jeans', 'embroidered jeans', 'studded jeans', 'rhinestone jeans', 'sequined jeans', 'metallic jeans', 'holographic jeans', 'glittery jeans', 'sparkly jeans', 'metallic leggings', 'holographic leggings', 'sequined leggings', 'glittery leggings', 'sparkly leggings', 'rhinestone leggings', 'beaded leggings', 'leather leggings', 'faux leather leggings', 'vinyl leggings', 'PVC leggings', 'latex leggings', 'mesh leggings', 'fishnet leggings', 'lace leggings', 'sheer leggings', 'opaque leggings', 'compression leggings', 'athletic leggings', 'yoga leggings', 'workout leggings', 'gym leggings', 'running leggings', 'capri leggings', 'cropped leggings', 'ankle leggings', 'full length leggings', 'high-waisted leggings', 'low-rise leggings', 'mid-rise leggings', 'printed leggings', 'patterned leggings', 'floral leggings', 'geometric leggings', 'animal print leggings', 'leopard print leggings', 'zebra print leggings', 'snake print leggings', 'tie-dye leggings', 'ombre leggings', 'gradient leggings', 'rainbow leggings', 'galaxy print leggings', 'space print leggings', 'cosmic leggings', 'nebula leggings', 'star print leggings', 'moon phase leggings'],
  indianOutfit: ['elegant sari', 'modern lehenga choli', 'stylish salwar kameez', 'ornate anarkali suit', 'fusion-style gown', 'traditional ghagra choli'],
  headwear: ['none', 'sparkly tiara', 'Santa hat', 'classic beret', 'flower crown', 'lilac head scarf', 'elegant hat', 'cozy beanie', 'stylish visor', 'trendy bucket hat', 'casual baseball cap', 'fascinator', 'sleek fedora', 'knitted slouchy hat', 'lace head band', 'feathered fascinator'],
  style: ['semi-realistic airbrushed'],
  gownStyle: ['elegant ballgown', 'mermaid silhouette dress', 'A-line princess gown', 'sleek evening gown', 'red carpet dress', 'couture masterpiece', 'ethereal fairy gown', 'sparkling celestial dress'],
  themedCostume: ['magical fairy', 'whimsical witch', 'superheroine', 'celestial goddess', 'fantasy warrior', 'anime magical girl', 'steampunk adventurer', 'cyberpunk operative', 'Ice Princess Gown', 'spooky cute witch (Halloween)', 'vampire princess (Halloween)', 'ghostly bride (Halloween)'],
  summerOutfit: ['boho chic sundress', 'trendy shorts and crop top', 'stylish beach cover-up', 'casual summer romper', 'flowing maxi dress'],
  christmasOutfit: ['cozy Christmas pajama set', 'stylish Christmas sweater', 'winter puffer jacket and skirt', 'Elegant Winter Gown', 'ugly Christmas sweater outfit', 'elegant holiday party dress', 'festive Santa-inspired outfit'],
  valentinesOutfit: ['romantic cocktail dress', 'elegant red gown', 'cute pink sweater and skirt', 'lacey top and trousers'],
  chicAutumnOutfit: ['knit_leather_combo', 'plaid_wrap_coat_white_pants', 'color_block_cardigan_jeans', 'brown_plaid_skirt_combo', 'beige_sweater_plaid_skirt'],
  chicWinterOutfit: ['leather_shearling_combo', 'burgundy_coat_cream_dress', 'gray_coat_green_dress', 'parisian_chic_plaid_skirt', 'pink_trench_black_dress', 'pink_coat_houndstooth_skirt', 'camel_coat_beige_pants'],
  chicStreetStyle: ['plaid_coat_turtleneck', 'camel_coat_trousers', 'poncho_jeans_red_boots', 'green_plaid_coat_black_dress'],
  businessChicOutfit: ['red_blazer_dress'],
  elegantProfessionalStyle: [
      'white_blazer_white_trousers',
      'brown_blazer_white_dress',
      'black_blazer_black_trousers',
      'houndstooth_vest_trousers',
      'maroon_plaid_skirt_combo'
  ],
  luxeChicStyle: [
      'sheer_blouse_jeans',
      'burgundy_cape_dress',
      'printed_turtleneck_skirt',
      'cream_jacket_black_trousers',
      'brown_slip_dress_blazer',
      'pink_fur_jacket_leather_pants',
      'brown_suede_monochrome',
      'brown_faux_fur_coat_beige_dress',
      'beige_fur_coat_snakeskin_boots',
      'cream_fur_monochrome',
      'camel_coat_black_dress',
      'red_coat_white_dress',
      'camel_coat_leather_pants',
      'fur_trim_cape',
      'olive_fur_coat_leather_pants',
      'fur_vest_leather_pants',
      'white_cropped_fur_jacket'
  ],
  freckles: ['none', 'soft freckles', 'sun-kissed freckles', 'a light sprinkle of freckles'],
  jewelry: ['none', 'a delicate gold necklace', 'chunky silver hoop earrings', 'pearl stud earrings', 'layered thin necklaces', 'a statement bracelet', 'dainty rings'],
  sceneDescription: [
    'none',
    'a soft-focus enchanted garden backdrop', 
    'a vibrant neon-lit city street backdrop', 
    'a dreamy cloud palace backdrop', 
    'a sparkly dance floor backdrop', 
    'a mystical enchanted forest backdrop', 
    'a sleek futuristic space station interior backdrop',
    'a cozy indoor Christmas scene with a fireplace',
    'a snowy outdoor scene with festive string lights',
    'a winter city street at dusk with bokeh lights',
    'a grand ice palace ballroom',
    'a bustling winter city street with bokeh lights',
    'a stylish European city street in winter',
    'an elegant, snowy courtyard with warm lights',
  ],
  lightingDescription: ['none', 'soft rainbow glow', 'dramatic spotlight', 'shimmering light', 'neon backlighting', 'golden hour warmth', 'ethereal moonlight', 'mystic fog', 'enchanted twilight', 'starlight glimmer', 'fairy dust sparkle', 'angelic radiance', 'sun-dappled glow', 'candlelit warmth', 'volumetric lighting', 'cinematic lighting', 'rim lighting', 'bioluminescent glow', 'shimmering crystal light'],
  plannerCategory: Object.keys(PLANNER_THEMES),
  plannerType: [], // This will be populated dynamically
  plannerPalette: ['main', 'winter', 'spring', 'summer', 'autumn'],
  plannerPropCombination: [], // This will be populated dynamically
  layeredOuterwear: ['none', 'elegant trench coat', 'classic wool coat', 'long wool coat', 'double-breasted wool coat', 'cashmere coat', 'peacoat', 'puffer coat', 'down jacket', 'quilted jacket', 'fur-trimmed coat', 'faux fur coat', 'teddy bear coat', 'shearling coat', 'parka', 'anorak', 'cape coat', 'wrap coat', 'belted coat', 'oversized coat', 'fitted coat', 'corduroy jacket (Autumn)', 'plaid flannel shacket (Autumn)', 'leather jacket (Autumn)'],
  layeredTop: ['none', 'cozy knitted sweater', 'chunky knit sweater', 'cable knit sweater', 'turtleneck sweater', 'cowl neck sweater', 'oversized sweater', 'cropped sweater', 'cardigan sweater', 'wrap sweater', 'pullover sweater', 'cashmere sweater', 'wool sweater', 'mohair sweater', 'angora sweater', 'alpaca sweater', 'fair isle sweater', 'nordic sweater', 'christmas sweater', 'ugly Christmas sweater', 'holiday sweater', 'snowflake sweater', 'warm flannel shirt (Autumn)', 'mock-neck sweater (Autumn)'],
  layeredScarf: ['none', 'knitted scarf', 'chunky knit scarf', 'cable knit scarf', 'infinity scarf', 'loop scarf', 'blanket scarf', 'oversized scarf', 'cashmere scarf', 'wool scarf', 'plaid scarf', 'tartan scarf', 'striped scarf', 'patterned scarf', 'fringed scarf', 'tasseled scarf', 'fur scarf', 'faux fur scarf', 'snood', 'neck warmer', 'cowl scarf', 'lightweight wool scarf (Autumn)'],
  layeredHat: ['none', 'knitted beanie', 'wool beanie', 'cashmere beanie', 'slouchy beanie', 'fitted beanie', 'pom-pom beanie', 'cable knit beanie', 'ribbed beanie', 'cuffed beanie', 'uncuffed beanie', 'watch cap', 'skull cap', 'toque', 'wool beret', 'cashmere beret', 'knitted beret', 'french beret', 'military beret', 'artist beret', 'tam o\'shanter', 'cloche hat', 'bucket hat', 'trapper hat', 'ushanka', 'aviator hat', 'bomber hat', 'fur hat', 'faux fur hat', 'ear flap hat', 'headband', 'ear warmers', 'earmuffs', 'felt fedora (Autumn)'],
  layeredGloves: ['none', 'knitted mittens', 'wool mittens', 'cashmere mittens', 'fingerless mittens', 'convertible mittens', 'leather gloves', 'suede gloves', 'knitted gloves', 'wool gloves', 'cashmere gloves', 'touchscreen gloves', 'driving gloves', 'opera gloves', 'elbow-length gloves', 'fur-lined gloves', 'thermal gloves', 'waterproof gloves', 'ski gloves', 'snowboard gloves', 'heated gloves', 'thin leather gloves (Autumn)'],
};

export const COLOR_PALETTES: ColorPalette[] = [
  {
    name: 'Sunset Glow',
    hair: ['copper red', 'golden blonde', 'strawberry blonde'],
    eyes: ['honey amber', 'warm hazel brown', 'golden hazel'],
    lips: ['sunset orange', 'coral shimmer', 'peach cream'],
    eyeshadow: ['sunset orange', 'shimmering gold', 'copper shimmer'],
    outfitStyle: ['boho chic outfit', 'summer festival outfit'],
    tops: ['peasant blouse', 'crochet halter', 'off-shoulder blouse'],
    bottoms: ['flowing maxi skirt', 'denim shorts', 'wide leg jeans']
  },
  {
    name: 'Ocean Breeze',
    hair: ['ash blonde', 'sky blue', 'platinum blonde'],
    eyes: ['ocean blue', 'sky blue', 'sea green', 'steel gray'],
    lips: ['nude beige', 'soft pink', 'peach fuzz'],
    eyeshadow: ['teal shimmer', 'ice blue', 'holographic silver'],
    outfitStyle: ['casual chic outfit', 'beach vacation wear'],
    tops: ['button-up shirt', 'silk camisole', 'bandeau crop top'],
    bottoms: ['denim shorts', 'flowing maxi skirt', 'light wash jeans']
  },
  {
    name: 'Forest Whisper',
    hair: ['dark brown', 'emerald green', 'chestnut brown', 'jet black'],
    eyes: ['forest green', 'emerald green', 'moss green', 'dark chocolate brown'],
    lips: ['berry gloss', 'nude brown', 'wine red'],
    eyeshadow: ['olive shimmer', 'soft brown', 'emerald green'],
    outfitStyle: ['boho chic outfit', 'dark academia outfit'],
    tops: ['oversized sweater', 'lace blouse', 'velvet corset'],
    bottoms: ['plaid skirt', 'dark wash jeans', 'pleated school skirt']
  },
  {
    name: 'Pastel Dream',
    hair: ['cotton candy pink', 'lavender purple', 'pastel blue', 'mint green'],
    eyes: ['rose pink', 'lavender purple', 'sky blue'],
    lips: ['bubblegum pink', 'baby pink', 'holographic shimmer'],
    eyeshadow: ['holographic pink', 'soft lavender', 'cotton candy clouds'],
    outfitStyle: ['kawaii outfit', 'fairy kei outfit', 'sweet lolita dress'],
    tops: ['ruffled corset', 'lace blouse', 'sparkly crop top'],
    bottoms: ['layered tulle skirt', 'pleated school skirt', 'tutu skirt']
  },
  {
    name: 'Monochrome Chic',
    hair: ['jet black', 'platinum blonde', 'silver gray', 'white blonde'],
    eyes: ['silver gray', 'dark chocolate brown', 'storm gray', 'charcoal gray'],
    lips: ['classic red', 'nude beige', 'deep plum', 'matte brown'],
    eyeshadow: ['smoky black', 'silver smoke', 'gunmetal gray'],
    outfitStyle: ['minimalist modern wear', 'punk rock outfit', 'gothic lolita dress'],
    tops: ['leather corset', 'button-up shirt', 'sheer mesh top'],
    bottoms: ['leather pants', 'plaid skirt', 'leather shorts']
  },
  {
    name: 'Vibrant Pop',
    hair: ['electric blue', 'hot pink', 'neon green', 'fire ombre'],
    eyes: ['electric blue', 'neon green', 'electric purple'],
    lips: ['fuchsia pink', 'neon orange', 'electric purple'],
    eyeshadow: ['electric purple', 'lime pop', 'neon pink', 'rainbow chrome'],
    outfitStyle: ['cyberpunk outfit', 'techno rave wear', 'y2k street wear'],
    tops: ['holographic crop top', 'mesh crop top', 'metallic bustier'],
    bottoms: ['holographic leggings', 'metallic shorts', 'mini skirt with tulle']
  },
  {
    name: 'Rose Gold Glam',
    hair: ['rose gold', 'strawberry blonde', 'light brown'],
    eyes: ['rose pink', 'golden hazel', 'warm hazel brown'],
    lips: ['rose gold shimmer', 'dusty rose', 'nude rose'],
    eyeshadow: ['rose gold', 'copper shimmer', 'champagne gold'],
    outfitStyle: ['glamorous party dress', 'cocktail party outfit'],
    tops: ['sequined crop top', 'satin camisole', 'satin corset'],
    bottoms: ['mini skirt with tulle', 'sequined skirt', 'satin skirt']
  },
  {
      name: 'Earthy Autumn',
      hair: ['auburn brown', 'copper red', 'chocolate brown', 'honey brown'],
      eyes: ['warm hazel brown', 'amber brown', 'olive green'],
      lips: ['cinnamon brown', 'burnt orange', 'berry gloss', 'brick red'],
      eyeshadow: ['warm bronze', 'sunset orange', 'copper shimmer', 'gold and brown duo chrome'],
      outfitStyle: ['cozy autumncore', 'dark academia outfit'],
      tops: ['chunky knit sweater', 'warm flannel shirt (Autumn)', 'mock-neck sweater (Autumn)'],
      bottoms: ['plaid skirt', 'dark wash jeans', 'pleated school skirt']
  }
];

export const ADVANCED_COORDINATION = {
  themes: ['glamorous', 'kawaii', 'cyberpunk', 'vintage', 'bohemian', 'gothic', 'sporty', 'winter', 'chicWinter', 'chicStreet', 'autumn', 'chicAutumn', 'summer', 'christmas', 'halloween', 'valentines', 'fantasy', 'planner', 'formal', 'indian', 'businessChic', 'elegantProfessional', 'luxeChic'],
  perfectCombinations: {
    glamorous: {
      outfitCategory: 'Detailed Outfit',
      specificCombos: [
        { hair: 'platinum blonde', eyes: 'sapphire blue', lips: 'ruby red', eyeshadow: 'shimmering gold', highlights: 'holographic silver', outfit: 'red carpet gown', top: 'sequined bustier', bottom: 'flowing maxi skirt' },
        { hair: 'jet black', eyes: 'emerald green', lips: 'deep plum', eyeshadow: 'galaxy purple', highlights: 'none', outfit: 'evening wear ensemble', top: 'rhinestone corset', bottom: 'mermaid skirt' },
        { hair: 'rose gold', eyes: 'golden amber', lips: 'rose gold shimmer', eyeshadow: 'sunset orange', highlights: 'rose gold shimmer', outfit: 'ballroom gown', top: 'metallic bustier', bottom: 'ballgown skirt' }
      ],
      hairStyles: ['long flowing', 'side swept', 'victory rolls', 'hollywood waves'],
      scenes: ['a sparkly dance floor backdrop', 'a sleek futuristic space station interior backdrop'],
      skinTones: ['porcelain', 'ivory', 'golden tan', 'caramel', 'rich bronze', 'deep ebony'],
    },
    kawaii: {
      outfitCategory: 'Detailed Outfit',
      specificCombos: [
        { hair: 'cotton candy pink', eyes: 'violet purple', lips: 'bubblegum pink', eyeshadow: 'holographic pink', highlights: 'rainbow prism', outfit: 'magical girl costume', top: 'ruffled corset', bottom: 'tutu skirt' },
        { hair: 'lavender purple', eyes: 'rose pink', lips: 'cotton candy pink', eyeshadow: 'galaxy purple', highlights: 'holographic silver', outfit: 'sweet lolita dress', top: 'lace blouse', bottom: 'layered tulle skirt' },
        { hair: 'pastel rainbow', eyes: 'sapphire blue', lips: 'baby pink', eyeshadow: 'rainbow chrome', highlights: 'rainbow prism', outfit: 'fairy kei outfit', top: 'ruffle blouse', bottom: 'bubble skirt' }
      ],
      hairStyles: ['twin pigtails', 'space buns', 'curly voluminous', 'magical girl twintails'],
      scenes: ['a soft-focus enchanted garden backdrop', 'a dreamy cloud palace backdrop'],
      skinTones: ['porcelain', 'ivory', 'light peach', 'soft pink', 'peachy cream', 'vanilla'],
    },
    cyberpunk: {
      outfitCategory: 'Detailed Outfit',
      specificCombos: [
        { hair: 'electric blue', eyes: 'electric blue', lips: 'electric blue', eyeshadow: 'electric blue', highlights: 'electric blue tips', outfit: 'cyberpunk outfit', top: 'metallic corset', bottom: 'metallic leggings' },
        { hair: 'neon green', eyes: 'neon green', lips: 'neon pink', eyeshadow: 'rainbow chrome', highlights: 'neon pink streaks', outfit: 'futuristic cyber wear', top: 'holographic crop top', bottom: 'holographic shorts' },
        { hair: 'holographic silver', eyes: 'electric purple', lips: 'metallic purple', eyeshadow: 'holographic pink', highlights: 'holographic silver', outfit: 'matrix style outfit', top: 'mesh crop top', bottom: 'leather pants' }
      ],
      hairStyles: ['cyberpunk mohawk', 'holographic flowing', 'straight sleek', 'asymmetrical cut'],
      scenes: ['a vibrant neon-lit city street backdrop', 'a sleek futuristic space station interior backdrop'],
      skinTones: ['porcelain', 'moonlit silver', 'cool ivory', 'steel gray undertone', 'cool bronze'],
    },
    vintage: {
      outfitCategory: 'Detailed Outfit',
      specificCombos: [
        { hair: 'platinum blonde', eyes: 'sapphire blue', lips: 'classic red', eyeshadow: 'champagne gold', highlights: 'none', outfit: '1950s pin-up dress', top: 'vintage corset', bottom: 'circle skirt' },
        { hair: 'auburn brown', eyes: 'emerald green', lips: 'cherry red', eyeshadow: 'warm bronze', highlights: 'none', outfit: 'rockabilly dress', top: 'halter corset', bottom: 'pencil skirt' },
        { hair: 'jet black', eyes: 'dark chocolate brown', lips: 'ruby red', eyeshadow: 'soft brown', highlights: 'none', outfit: '1960s mod outfit', top: 'button-up shirt', bottom: 'A-line mini skirt' }
      ],
       hairStyles: ['victory rolls', 'retro beehive', 'finger waves', 'pin curls'],
       scenes: ['a soft-focus enchanted garden backdrop', 'a mystical enchanted forest backdrop'],
       skinTones: ['porcelain', 'ivory', 'golden tan', 'warm beige', 'honey brown', 'caramel'],
    },
    bohemian: {
      outfitCategory: 'Detailed Outfit',
      specificCombos: [
        { hair: 'honey brown', eyes: 'green hazel', lips: 'coral pink', eyeshadow: 'warm bronze', highlights: 'golden blonde', outfit: 'boho chic outfit', top: 'peasant blouse', bottom: 'flowing maxi skirt' },
        { hair: 'caramel brown', eyes: 'amber brown', lips: 'nude coral', eyeshadow: 'sunset orange', highlights: 'caramel brown', outfit: 'festival celebration outfit', top: 'lace crop top', bottom: 'denim shorts' },
        { hair: 'golden blonde', eyes: 'honey brown', lips: 'peachy nude', eyeshadow: 'golden honey', highlights: 'honey blonde', outfit: 'indie fashion look', top: 'embroidered corset', bottom: 'wide leg jeans' }
      ],
      hairStyles: ['beach waves', 'braided crown', 'loose curls', 'messy bun'],
      scenes: ['a soft-focus enchanted garden backdrop', 'a mystical enchanted forest backdrop'],
      skinTones: ['golden tan', 'warm bronze', 'caramel', 'honey brown', 'medium olive', 'sun-kissed'],
    },
    gothic: {
      outfitCategory: 'Detailed Outfit',
      specificCombos: [
        { hair: 'jet black', eyes: 'deep purple', lips: 'blood red', eyeshadow: 'plum smoke', highlights: 'deep purple', outfit: 'gothic lolita dress', top: 'gothic corset', bottom: 'tiered ruffle skirt' },
        { hair: 'midnight black', eyes: 'silver gray', lips: 'deep plum', eyeshadow: 'smoky black', highlights: 'silver gray', outfit: 'vampire gothic dress', top: 'lace blouse', bottom: 'lace skirt' },
        { hair: 'deep purple', eyes: 'ruby red', lips: 'gothic purple', eyeshadow: 'midnight black', highlights: 'none', outfit: 'dark academia outfit', top: 'velvet corset', bottom: 'leather pants' }
      ],
      hairStyles: ['straight sleek', 'long flowing', 'asymmetrical cut', 'gothic lolita curls'],
      scenes: ['a mystical enchanted forest backdrop', 'a vibrant neon-lit city street backdrop'],
      skinTones: ['porcelain', 'ivory', 'cool ivory', 'pale rose', 'cool beige', 'moonlight pale'],
    },
    sporty: {
      outfitCategory: 'Detailed Outfit',
      specificCombos: [
        { hair: 'honey blonde', eyes: 'dark chocolate brown', lips: 'coral pink', eyeshadow: 'warm bronze', highlights: 'honey blonde', outfit: 'athletic wear outfit', top: 'sports bra style top', bottom: 'athletic leggings' },
        { hair: 'chocolate brown', eyes: 'warm hazel brown', lips: 'nude pink', eyeshadow: 'soft brown', highlights: 'none', outfit: 'yoga fashion look', top: 'sports bra style top', bottom: 'yoga leggings' },
        { hair: 'caramel brown', eyes: 'emerald green', lips: 'peachy nude', eyeshadow: 'peachy coral', highlights: 'caramel brown', outfit: 'gym chic ensemble', top: 'bralette top', bottom: 'gym shorts' }
      ],
      hairStyles: ['high ponytail', 'messy bun', 'straight with bangs', 'french braids'],
      scenes: ['a vibrant neon-lit city street backdrop', 'a sparkly dance floor backdrop'],
      skinTones: ['golden tan', 'warm bronze', 'caramel', 'honey brown', 'medium beige', 'sun-kissed'],
    },
    winter: {
        outfitCategory: 'Winter Wear',
    },
    chicWinter: {
        outfitCategory: 'Chic Winter Outfit',
    },
    chicStreet: {
        outfitCategory: 'Chic Street Style',
    },
    autumn: {
        outfitCategory: 'Autumn Wear',
    },
    chicAutumn: {
      outfitCategory: 'Chic Autumn Outfit',
    },
    summer: {
        outfitCategory: 'Summer Outfit',
    },
    christmas: {
      outfitCategory: 'Christmas Outfit',
    },
    halloween: {
      outfitCategory: 'Themed Costume',
      themedCostumes: ['spooky cute witch (Halloween)', 'vampire princess (Halloween)', 'ghostly bride (Halloween)'],
    },
    valentines: {
        outfitCategory: 'Valentines Outfit',
    },
    fantasy: {
        outfitCategory: 'Themed Costume',
        themedCostumes: ['magical fairy', 'celestial goddess', 'fantasy warrior', 'whimsical witch', 'Ice Princess Gown'],
    },
    formal: {
      outfitCategory: 'Formal Gown',
      gowns: ['elegant ballgown', 'mermaid silhouette dress', 'A-line princess gown', 'red carpet dress'],
      hairStyles: ['elegant updo', 'hollywood waves', 'sleek high ponytail', 'braided crown'],
    },
    planner: {
      outfitCategory: 'Planner Outfit',
      categories: Object.keys(PLANNER_THEMES),
      hairStyles: ['messy bun', 'high ponytail', 'sleek bob', 'straight with bangs'],
    },
    indian: {
      outfitCategory: 'Indian Outfit',
      indianOutfits: ['elegant sari', 'modern lehenga choli', 'stylish salwar kameez', 'ornate anarkali suit'],
      hairColors: ['jet black', 'dark brown', 'chocolate brown', 'mahogany'],
      eyeColors: ['dark chocolate brown', 'honey brown', 'warm hazel brown'],
      lipColors: ['deep plum', 'ruby red', 'rose pink', 'nude brown'],
      eyeshadowColors: ['shimmering gold', 'warm bronze', 'smoky black', 'emerald green'],
      skinTones: ['golden tan', 'caramel', 'honey brown', 'rich bronze', 'deep brown', 'cocoa'],
      hairStyles: ['long flowing', 'braided crown', 'side swept', 'elegant updo'],
    },
    businessChic: {
      outfitCategory: 'Business Chic Outfit',
    },
    elegantProfessional: {
        outfitCategory: 'Elegant Professional Style',
    },
    luxeChic: {
        outfitCategory: 'Luxe & Chic Style',
    }
  }
};<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Chibi Ideogram Prompt Generator</title>
    <script src="https://cdn.tailwindcss.com"></script>
<script type="importmap">
{
  "imports": {
    "react/": "https://aistudiocdn.com/react@^19.2.0/",
    "react": "https://aistudiocdn.com/react@^19.2.0",
    "react-dom/": "https://aistudiocdn.com/react-dom@^19.2.0/"
  }
}
</script>
</head>
<body class="bg-gradient-to-br from-pink-100 via-rose-100 to-white min-h-screen">
    <div id="root"></div>
</body>
</html>
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';

const rootElement = document.getElementById('root');
if (!rootElement) {
  throw new Error("Could not find root element to mount to");
}

const root = ReactDOM.createRoot(rootElement);
root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
{
  "name": "Chibi Ideogram Prompt Generator",
  "description": "Create stunning chibi Bratz-style characters with detailed control over every feature. Generate detailed prompts for AI image generators like Ideogram.",
  "requestFramePermissions": []
}  "name": "Chibi Ideogram Prompt Generator",
  "description": "Create stunning chibi Bratz-style characters with detailed control over every feature. Generate detailed prompts for AI image generators like Ideogram.",
  "requestFramePermissions": []
}

import { FormData } from '../types';
import { PLANNER_THEMES, PLANNER_COLOR_PALETTES } from '../constants';

const formatListWithAnd = (list: string[]): string => {
    if (!list || list.length === 0) {
        return '';
    }
    if (list.length === 1) {
        return list[0];
    }
    if (list.length === 2) {
        return `${list[0]} and ${list[1]}`;
    }
    const last = list[list.length - 1];
    const rest = list.slice(0, list.length - 1);
    return `${rest.join(', ')}, and ${last}`;
};

const getPropsText = (propCombination: string): string => {
    const propsMap: { [key: string]: string } = {
        // Self-Care & Wellness
        'candle_tea_mug': 'She is cozily holding a warm mug of tea in her hands.',
        'face_mask_blanket': 'She is comfortably wrapped in a cozy blanket while holding a jar of face mask.',
        'skincare_headband': 'Wearing a soft spa headband, she presents a chic bottle of skincare serum.',
        'yoga_mat_water_bottle': 'She holds a rolled-up yoga mat under one arm and a water bottle in her hand.',
        'journal_diffuser': 'She is standing while holding her beautiful journal open, ready to write.',
        'bath_bomb_towel': 'She holds a colorful bath bomb in one hand and a soft, folded towel in the other.',
        'crystal_palo_santo': 'She is holding a glowing healing crystal and a stick of palo santo.',
        'sleep_mask_herbal_tea': 'She holds a luxurious sleep mask and a warm cup of herbal tea.',
        'smoothie_wellness_book': 'She is holding a vibrant, healthy smoothie and a book about wellness.',

        // Mental Health, Gratitude & Faith
        'bible_prayer_journal': 'She holds her bible and a prayer journal close to her heart.',
        'gratitude_jar_pen': 'She holds a gratitude jar in one hand and a pen in the other, ready to add a note.',
        'cross_necklace_coffee': 'She is holding a warm coffee cup, wearing a delicate cross necklace.',
        'affirmation_cards_candle': 'She is looking at a set of affirmation cards she is holding.',
        'book_highlighter': 'She holds an inspiring book open with a highlighter in hand.',
        'feather_journal': 'She holds a single, beautiful feather as if it were a pen, poised over an open journal.',
        'rosary_beads_prayer_book': 'She holds a set of rosary beads which are draped over a small prayer book.',
        'coloring_book_pencils': 'She holds a mindfulness coloring book and a handful of colored pencils.',
        'succulent_quote_card': 'She is holding a small potted succulent and a card with a positive quote.',

        // Fitness, Health & Meal
        'dumbbell_smoothie': 'She holds a dumbbell in one hand and a healthy smoothie in the other.',
        'meal_prep_container_list': 'She proudly holds a freshly made meal prep container and her grocery list.',
        'measuring_tape_water_bottle': 'She holds a water bottle and a measuring tape, tracking her progress.',
        'recipe_book_spoon': 'She holds a recipe book open with a wooden spoon.',
        'salad_bowl_tracker': 'She holds a fresh salad bowl and her nutrition tracker notebook.',
        'jump_rope_stopwatch': 'She has a jump rope looped over her shoulder and holds a stopwatch.',
        'apple_fitness_tracker': 'She holds a crisp apple while checking her fitness tracker watch on her other wrist.',
        'protein_shake_gloves': 'She is holding a protein shake bottle, wearing stylish workout gloves.',
        'chef_knife_cutting_board': 'She expertly holds a chef\'s knife in one hand and a cutting board with freshly chopped vegetables in the other.',

        // Beauty, Fashion & Lifestyle
        'makeup_brush_perfume': 'She delicately holds a makeup brush in one hand and a beautiful bottle of perfume in the other.',
        'compact_mirror_lipstick': 'She is touching up her makeup, holding a compact mirror and a tube of lipstick.',
        'sunglasses_shopping_bag': 'She holds a stylish shopping bag on her arm, holding a pair of sunglasses.',
        'nail_polish_planner': 'She stands holding a bottle of nail polish in one hand and her planner notebook in the other.',
        'hairdryer_phone': 'She holds a hairdryer in one hand and her phone in the other.',
        'measuring_tape_sketchbook': 'She has a clothing measuring tape draped around her neck and is holding a fashion sketchbook.',
        'high_heel_handbag': 'She is holding a single, elegant high heel shoe in one hand and a designer handbag in the other.',
        'eyeshadow_palette_brushes': 'She holds an open eyeshadow palette and a set of makeup brushes.',
        'silk_scarf_earrings': 'She is elegantly holding a beautiful silk scarf, drawing attention to her sparkling earrings.',

        // Business, Productivity & Goals
        'laptop_planner': 'She holds a slim laptop and her planner notebook together.',
        'clipboard_pencil': 'She holds a clipboard and a pencil, ready to take notes.',
        'coffee_cup_smartphone': 'She holds a warm coffee cup and her smartphone.',
        'todo_list_pen': 'She holds a to-do list and a pen, checking off a task.',
        'calendar_sticky_notes': 'She is holding her calendar and some colorful sticky notes.',
        'business_cards_pen': 'She is holding a stack of her professional business cards and an elegant pen.',
        'tablet_charts_stylus': 'She holds a tablet displaying business charts and a stylus.',
        'motivational_book_highlighter': 'She is holding a motivational book with a highlighter, marking an important passage.',
        'headset_open_laptop': 'She wears a professional headset and holds a sleek, open laptop.',

        // Social Media, Content & Marketing
        'phone_ring_light': 'She is holding her phone, which is mounted on a small ring light.',
        'tablet_stylus': 'She is standing, holding a tablet and drawing on it with a stylus pen.',
        'microphone_camera': 'She holds a vlogging camera with a microphone attached.',
        'laptop_coffee_mug': 'She stands, holding a laptop under one arm and a coffee mug in her hand.',
        'social_icon_card_binder': 'She holds her planner binder and a social media icon card.',
        'podcast_mic_headphones': 'She holds a professional podcasting microphone, wearing headphones.',
        'drone_controller_phone': 'She holds a drone controller, looking at the video feed on her phone.',
        'polaroids_content_calendar': 'She holds a content calendar in one hand and a fan of polaroid photos in the other.',
        'storyboard_markers': 'She is holding a storyboard and a handful of colorful markers.',

        // Budget, Finance & Business Goals
        'calculator_dollar_bills': 'She holds a calculator and a fan of dollar bills.',
        'piggy_bank_notepad': 'She holds her piggy bank and a notepad for budgeting.',
        'wallet_receipt': 'She is holding her wallet and checking a receipt.',
        'credit_card_laptop': 'She is standing, holding a laptop in one arm and a credit card in her other hand.',
        'money_bag_tracker': 'She holds a small money bag and her goal tracker board.',
        'savings_jar_pen': 'She is dropping a coin into a glass jar labeled "Savings" and a pen.',
        'checkbook_fountain_pen': 'She is holding a checkbook and a fancy fountain pen.',
        'gold_coins_ledger': 'She holds a stack of gold coins and an old-fashioned ledger book.',
        'stock_chart_tablet_coffee': 'She is analyzing a stock market chart on a tablet while holding a cup of coffee.',

        // Study, Academic & Homeschool
        'stack_of_books_pencil': 'She holds a stack of books and a pencil.',
        'grad_cap_clipboard': 'Wearing a graduation cap, she holds a clipboard.',
        'notebook_highlighter': 'She holds an open notebook and a highlighter.',
        'coffee_mug_textbook': 'She is standing while holding an open textbook and a coffee mug.',
        'backpack_ruler': 'She is holding her backpack and a ruler.',
        'globe_compass': 'She is holding a small globe in one hand and a compass in the other.',
        'protractor_calculator': 'She holds a protractor and a graphing calculator, ready for math class.',
        'science_flask_goggles': 'She wears safety goggles and carefully holds a science flask with colored liquid.',
        'artist_palette_paintbrush': 'She holds an artist\'s palette and a paintbrush, with a dab of paint on her cheek.',

        // Home, Cleaning & Family
        'cleaning_spray_checklist': 'She holds a cleaning spray bottle and a checklist board.',
        'grocery_bag_notepad': 'She holds a grocery bag and a notepad with her list.',
        'plant_pot_planner': 'She holds a small potted plant and her planner.',
        'calendar_pen': 'She holds her calendar and a pen to mark a date.',
        'baby_bottle_diaper_bag': 'She holds a baby bottle and her diaper bag.',
        'folded_towels_laundry_basket': 'She is holding a stack of neatly folded towels over a laundry basket.',
        'feather_duster_gloves': 'She wears cute rubber gloves and holds a fluffy feather duster.',
        'crayons_child_drawing': 'She proudly holds up a child\'s colorful drawing and a box of crayons.',
        'measuring_cups_recipe_card': 'She is holding a set of measuring cups and a recipe card.',

        // Event, Holiday & Wedding
        'wrapped_gift_clipboard': 'She holds a beautifully wrapped gift and a checklist clipboard.',
        'bouquet_calendar': 'She holds a bouquet of flowers and a calendar.',
        'ring_box_planner': 'She holds an open wedding ring box and her planner.',
        'christmas_ornament_mug': 'She holds a festive mug and a shiny Christmas ornament.',
        'party_balloon_notepad': 'She holds a party balloon and a notepad.',
        'invitations_calligraphy_pen': 'She is writing on a stack of elegant invitations with a calligraphy pen.',
        'wedding_cake_fork': 'She holds a plate with a delicious slice of wedding cake and a fork.',
        'champagne_flutes': 'She is holding a bottle of champagne and two elegant champagne flutes.',
        'party_popper_hat': 'She is wearing a festive party hat and holding a party popper.',

        // Travel & Vacation
        'suitcase_passport': 'She holds her passport and the handle of a small suitcase.',
        'ticket_map': 'She holds an airplane ticket and a map.',
        'sunglasses_camera': 'She holds a camera and a pair of sunglasses.',
        'travel_mug_journal': 'She holds a travel mug and her travel journal.',
        'phone_globe': 'She holds her phone and a mini globe.',
        'compass_vintage_map': 'She holds a vintage compass over an old, unfolded map.',
        'seashell_sunscreen': 'She holds up a beautiful seashell and a bottle of sunscreen.',
        'binoculars_guide': 'She has binoculars hanging from her neck and is holding a travel guide book.',
        'sun_hat_tropical_drink': 'She is holding a tropical drink with a little umbrella, wearing a large sun hat.',
    };
    return propsMap[propCombination] || '';
};

const getPlannerBackgroundText = (category: string): string => {
    const backgroundMap: { [key: string]: string } = {
        'PRODUCTIVITY & ORGANIZATION': 'a modern, minimalist backdrop with subtle geometric patterns and a professional color palette',
        'READING & STUDY': 'a cozy, minimalist backdrop resembling a library or study nook, with soft, warm lighting',
        'BUSINESS & CONTENT CREATION': 'a bright, modern backdrop with minimalist social media icons and a vibrant, eye-catching color scheme',
        'SELF-CARE, HEALTH & WELLNESS': 'a serene, uncluttered studio backdrop with soft, calming colors and subtle yoga-themed patterns',
        'SPIRITUAL & MANIFESTATION': 'a peaceful, soft-focus backdrop with delicate botanical or celestial line art and warm, gentle colors',
        'LIFE & FAMILY': 'a cozy, minimalist backdrop with simple line art of home decor items and a warm color scheme',
        'TRAVEL & LIFESTYLE': 'an abstract map-themed backdrop with soft pastel colors and whimsical travel icons',
        'MONEY & BUSINESS TRACKING': 'a clean, abstract background with minimalist charts and subtle gold accents',
        'FAITH & MINDFULNESS': 'a peaceful, soft-focus backdrop with delicate botanical line art and warm, gentle colors'
    };
    return backgroundMap[category] || 'a simple, uncluttered backdrop with soft colors';
};

export const buildPrompt = (form: FormData): string => {
    const headwearText = form.headwear !== 'none' ? ` with ${form.headwear}` : '';
    const hairAccessoryText = form.hairAccessory && form.hairAccessory !== 'none' ? `, adorned with ${form.hairAccessory}` : '';
    const extra = form.extraDescription ? `, ${form.extraDescription}` : '';
    const colorPrefix = form.outfitColor && form.outfitColor !== 'none' ? `${form.outfitColor} ` : '';
    const frecklesText = form.freckles && form.freckles !== 'none' ? ` with a cute sprinkle of ${form.freckles} across her nose` : '';
    const jewelryText = form.jewelry && form.jewelry !== 'none' ? ` and wears ${form.jewelry}` : '';

    let outfitText = '';
    let propsText = '';
    let nailText = '';
    
    if (form.nailStyle && form.nailStyle !== 'none') {
        nailText = `Her hands are beautifully manicured with ${form.nailStyle}.`;
    }
    
    // Automatic scene and lighting for themed outfits
    const sceneMap: {[key: string]: { scene: string, lighting: string }} = {
        'Winter Wear': { scene: 'a mystical enchanted forest backdrop', lighting: 'ethereal moonlight' },
        'Chic Winter Outfit': { scene: 'a chic, modern interior with minimalist furniture', lighting: 'soft, ambient lighting' },
        'Autumn Wear': { scene: 'a mystical enchanted forest backdrop', lighting: 'golden hour warmth' },
        'Chic Autumn Outfit': { scene: 'a stylish, minimalist city street with autumn leaves', lighting: 'golden hour warmth' },
        'Chic Street Style': { scene: 'a bustling winter city street with bokeh lights', lighting: 'golden hour warmth'},
        'Summer Outfit': { scene: 'a sparkly dance floor backdrop', lighting: 'golden hour warmth' },
        'Valentines Outfit': { scene: 'a soft-focus romantic garden backdrop', lighting: 'soft rainbow glow' },
        'Themed Costume': { scene: 'a mystical enchanted forest backdrop', lighting: 'an ethereal glow' },
        'Formal Gown': { scene: 'a sparkly dance floor backdrop', lighting: 'dramatic spotlight' },
        'Indian Outfit': { scene: 'an ornate, soft-focus palace interior backdrop', lighting: 'golden hour warmth' },
        'Business Chic Outfit': { scene: 'a sleek, minimalist office or studio backdrop', lighting: 'soft, professional studio lighting' },
        'Elegant Professional Style': { scene: 'a modern, minimalist high-rise office with a city view', lighting: 'bright, natural window lighting' },
        'Luxe & Chic Style': { scene: 'a luxurious, minimalist city apartment with a skyline view', lighting: 'soft, natural afternoon light' },
    };

    let finalBackground = form.sceneDescription;
    let finalLighting = form.lightingDescription;

    if (sceneMap[form.outfitCategory]) {
        finalBackground = sceneMap[form.outfitCategory].scene;
        finalLighting = sceneMap[form.outfitCategory].lighting;
    }


    switch (form.outfitCategory) {
        case 'Winter Wear':
        case 'Autumn Wear':
            const layeredItems = [
                form.layeredOuterwear,
                form.layeredTop,
                form.layeredScarf,
                form.layeredHat,
                form.layeredGloves
            ].filter(item => item && item !== 'none');

            if (layeredItems.length > 0) {
                const clothingList = formatListWithAnd(layeredItems.map(item => item.replace(' (Autumn)', '')));
                outfitText = `She wears a cozy layered ${form.outfitCategory === 'Autumn Wear' ? 'autumn' : 'winter'} outfit consisting of ${clothingList}${jewelryText}${extra}.`;
            } else {
                outfitText = `She wears a cozy ${form.outfitCategory === 'Autumn Wear' ? 'autumn' : 'winter'} outfit${jewelryText}${extra}.`;
            }
            break;

        case 'Chic Autumn Outfit':
            switch(form.chicAutumnOutfit) {
                case 'knit_leather_combo':
                    outfitText = `She wears a modern, chic autumn ensemble in warm, earthy tones. Her top is a cozy, chunky knit turtleneck sweater in light beige, paired with high-waisted, form-fitting faux leather pants in a rich caramel brown with a distinctive tie-front belt. She wears a chunky gold chain necklace over the turtleneck${jewelryText}${extra}.`;
                    propsText = 'She holds a pale blush clutch bag with a large, gold accent.';
                    break;
                case 'plaid_wrap_coat_white_pants':
                    outfitText = `She wears a stylish autumn outfit featuring a brown, gray, and cream plaid wrap coat tied at the waist, paired with crisp white leggings and knee-high brown suede boots. She wears oversized brown sunglasses${jewelryText}${extra}.`;
                    break;
                case 'color_block_cardigan_jeans':
                    outfitText = `She wears a casual chic autumn outfit. A cozy color-block wrap cardigan in shades of brown, orange, and cream is layered over a simple white halter top, paired with classic dark wash skinny jeans. She wears tall brown suede boots${jewelryText}${extra}.`;
                    propsText = 'She carries a quilted brown leather handbag with a gold chain strap.';
                    break;
                case 'brown_plaid_skirt_combo':
                    outfitText = `She wears a preppy autumn outfit featuring a rich brown turtleneck sweater and a double-breasted brown coat. This is paired with a high-waisted A-line skirt in a brown, cream, and orange plaid pattern. She wears slouchy brown suede boots${jewelryText}${extra}.`;
                    propsText = 'She carries a structured brown leather handbag.';
                    break;
                case 'beige_sweater_plaid_skirt':
                    outfitText = `She wears a cozy and chic autumn outfit. A cropped beige turtleneck sweater with balloon sleeves is paired with a high-waisted pencil skirt in a brown, black, and white plaid pattern. She wears black leather knee-high boots and a black flat-brimmed hat${jewelryText}${extra}.`;
                    propsText = 'She holds a black leather handbag.';
                    break;
            }
            break;

        case 'Chic Winter Outfit':
             switch(form.chicWinterOutfit) {
                case 'leather_shearling_combo':
                    outfitText = `She wears a contemporary, high-contrast winter ensemble. Her base layer is a sleek, form-fitting solid black bodysuit. The main focus is an oversized, cropped black faux leather jacket with thick white shearling trim, a dramatic lapel, and wide cuffs, worn stylishly off the shoulders${jewelryText}${extra}.`;
                    propsText = 'She carries a black leather shoulder bag with a distinctive curved saddle shape.';
                    break;
                case 'burgundy_coat_cream_dress':
                    outfitText = `She wears an elegant winter outfit consisting of a long, cream-colored turtleneck knit dress, accented with a metallic gold belt. A warm burgundy wool coat is draped over her shoulders, complemented by a cozy beige, red, and green plaid scarf${jewelryText}${extra}.`;
                    break;
                case 'gray_coat_green_dress':
                    outfitText = `She wears a sophisticated winter outfit. A long, elegant gray wool coat is layered over a form-fitting dark green ribbed maxi dress with long bell sleeves${jewelryText}${extra}.`;
                    propsText = 'She carries a matching dark green luxury handbag and wears tall, shiny dark green boots.';
                    break;
                case 'parisian_chic_plaid_skirt':
                    outfitText = `She wears a chic Parisian-inspired winter outfit. A classic black coat is layered over a black long-sleeve turtleneck top, paired with a black and white plaid mini skirt. The look is accented with bold red accessories: a red beret, knee-high red boots, and a red handbag${jewelryText}${extra}.`;
                    break;
                case 'pink_trench_black_dress':
                    outfitText = `She wears a stylish winter outfit, pairing a long, black cable-knit turtleneck dress with a vibrant pink double-breasted trench coat, belted at the waist${jewelryText}${extra}.`;
                    break;
                case 'pink_coat_houndstooth_skirt':
                    outfitText = `She wears a chic and feminine winter outfit. It features a long, pink double-breasted wool coat, a simple black short-sleeve turtleneck, and a high-waisted midi pencil skirt in a classic pink and black houndstooth pattern${jewelryText}${extra}.`;
                    break;
                case 'camel_coat_beige_pants':
                    outfitText = `She wears a minimalist and sophisticated winter outfit. A timeless camel-colored wool coat is layered over a black turtleneck sweater and paired with elegant, wide-leg beige trousers${jewelryText}${extra}.`;
                    propsText = 'She holds a black coffee cup and a black structured handbag.';
                    break;
            }
            break;

        case 'Chic Street Style':
            switch(form.chicStreetStyle) {
                case 'plaid_coat_turtleneck':
                    outfitText = `She wears a chic street style outfit, featuring a cozy white chunky knit turtleneck sweater layered under a stylish pink and beige plaid coat. She wears a classic beret${jewelryText}${extra}.`;
                    propsText = 'She is holding a festive coffee cup with whipped cream and a candy cane.';
                    finalBackground = 'a bustling winter city street with bokeh lights';
                    break;
                case 'camel_coat_trousers':
                    outfitText = `She wears a sophisticated street style outfit, featuring a cream ribbed turtleneck sweater and smart blue-gray trousers, layered under a classic camel overcoat${jewelryText}${extra}.`;
                    propsText = 'She is holding a warm cup of coffee.';
                    finalBackground = 'a stylish European city street in winter';
                    break;
                case 'poncho_jeans_red_boots':
                    outfitText = `She wears a bold and stylish street style outfit. A cream and red striped poncho is layered over a simple white long-sleeve top and dark wash high-waisted skinny jeans. The look is completed with a wide-brimmed red hat and striking red thigh-high boots${jewelryText}${extra}.`;
                    break;
                case 'green_plaid_coat_black_dress':
                    outfitText = `She wears a preppy-chic street style outfit. A double-breasted plaid coat in shades of green, blue, and white is layered over a simple black sleeveless mini dress. She wears tall, dark blue suede boots${jewelryText}${extra}.`;
                    break;
            }
            break;
            
        case 'Summer Outfit':
             outfitText = `She wears a stylish ${colorPrefix}${form.summerOutfit}${jewelryText}${extra}.`;
             break;
        case 'Christmas Outfit':
             switch(form.christmasOutfit) {
                case 'cozy Christmas pajama set':
                    outfitText = `She wears a cute and festive two-piece Christmas pajama set with a long-sleeved crop top and matching skirt, decorated with gingerbread men and snowflakes${jewelryText}${extra}.`;
                    propsText = 'She is holding a plate of delicious chocolate chip cookies and a glass of milk.';
                    finalBackground = 'a cozy indoor Christmas scene with a fireplace';
                    finalLighting = 'a soft festive glow';
                    break;
                case 'stylish Christmas sweater':
                    outfitText = `She wears a stylish blue Christmas sweater with reindeer and snowflake patterns, featuring a cozy white faux fur collar and cuffs${jewelryText}${extra}.`;
                    propsText = 'She is holding a beautifully wrapped festive gift box with a large bow.';
                     finalBackground = 'a snowy outdoor scene with festive string lights';
                    finalLighting = 'a soft festive glow';
                    break;
                case 'winter puffer jacket and skirt':
                    outfitText = `She wears a stylish winter outfit, including a light blue puffer jacket with a fur-trimmed hood, a pink ribbed turtleneck sweater, and a shiny pink pleated skirt${jewelryText}${extra}.`;
                    propsText = 'She holds a small, beautifully wrapped gift box.';
                    finalBackground = 'a winter city street at dusk with bokeh lights';
                    finalLighting = 'ethereal moonlight';
                    break;
                case 'Elegant Winter Gown':
                    outfitText = `She wears an elegant winter gown in a soft, shimmering fabric with a plush faux fur collar and cuffs, accented with a large, sparkling bow at the neck. She wears matching elegant gloves${jewelryText}${extra}.`;
                    propsText = 'She is holding a plate with a small, delicate pastry topped with berries.';
                    finalBackground = 'an elegant, snowy courtyard with warm lights';
                    finalLighting = 'soft rainbow glow';
                    break;
                default:
                    outfitText = `She wears a festive ${colorPrefix}${form.christmasOutfit}${jewelryText}${extra}.`;
                    finalBackground = 'a festive, yet simple backdrop with artistic snowflakes, stars, or other seasonal patterns in soft-focus';
                    finalLighting = 'a soft festive glow';
             }
             break;
        case 'Valentines Outfit':
             outfitText = `She wears a beautiful ${colorPrefix}${form.valentinesOutfit}${jewelryText}${extra}.`;
             break;
        
        case 'Planner Outfit':
            const category = form.plannerCategory as keyof typeof PLANNER_THEMES;
            const plannerDetails = PLANNER_THEMES[category]?.find(p => p.value === form.plannerType);
            
            if (plannerDetails) {
                outfitText = `She wears ${plannerDetails.outfit}${jewelryText}${extra}. Her overall aesthetic is ${plannerDetails.aesthetic}.`;
                propsText = getPropsText(plannerDetails.prop);
            } else {
                // Fallback
                outfitText = `She wears a stylish and professional outfit suitable for planning${jewelryText}${extra}.`;
                if (form.plannerPropCombination) {
                    propsText = `${getPropsText(form.plannerPropCombination)}`;
                }
            }

            let backgroundText = getPlannerBackgroundText(form.plannerCategory);
            
            const paletteKey = form.plannerPalette.toLowerCase();
            const colors = PLANNER_COLOR_PALETTES[category]?.[paletteKey];
            if (colors && colors.length > 0) {
                const colorNames = colors.map(c => c.split(' #')[0]);
                const colorString = formatListWithAnd(colorNames);
                backgroundText += `. The color palette features ${colorString}.`;
            }
            
            finalBackground = backgroundText;
            break;

        case 'Formal Gown':
            if (form.gownStyle && form.gownStyle !== 'none') {
                outfitText = `She wears a stunning ${colorPrefix}${form.gownStyle}${jewelryText}${extra}.`;
            }
            break;

        case 'Indian Outfit':
            outfitText = `She wears a beautiful ${form.indianOutfit}${jewelryText}${extra}.`;
            break;
            
        case 'Business Chic Outfit':
            outfitText = `She wears an elegant and professional short-sleeved, double-breasted blazer dress in a rich burgundy red. The dress features a notched lapel, a pleated skirt, and is accented with sophisticated gold buttons${jewelryText}${extra}.`;
            propsText = 'She holds a matching burgundy patent leather clutch bag.';
            break;

        case 'Elegant Professional Style':
            switch (form.elegantProfessionalStyle) {
                case 'white_blazer_white_trousers':
                    outfitText = `She wears an exceptionally chic and monochromatic all-white professional outfit. It consists of a structured white blazer paired with matching high-waisted, wide-leg white trousers. Underneath the blazer, she wears a simple brown form-fitting top, adding a touch of warm contrast${jewelryText}${extra}.`;
                    propsText = 'She is holding a small, elegant white handbag.';
                    break;
                case 'brown_blazer_white_dress':
                    outfitText = `She wears a sophisticated and elegant professional outfit. The centerpiece is a beautiful sleeveless, strapless white A-line dress with a full skirt. Layered over it is a classic, tailored brown blazer, giving the look a professional yet soft feel${jewelryText}${extra}.`;
                    propsText = 'She carries a stylish two-tone handbag in brown and white.';
                    break;
                case 'black_blazer_black_trousers':
                    outfitText = `She wears a powerful and chic all-black ensemble. It features a sleek, tailored black blazer paired with matching formal black trousers. A simple black top is worn underneath, creating a sharp, monochromatic silhouette${jewelryText}${extra}.`;
                    propsText = 'She holds a classic black designer handbag.';
                    break;
                case 'houndstooth_vest_trousers':
                    outfitText = `She wears a trendy yet professional outfit with a classic pattern. The main piece is a stylish, sleeveless V-neck vest in a black and white houndstooth pattern. This is paired with classic, high-waisted black formal trousers${jewelryText}${extra}.`;
                    propsText = 'She carries a quilted cream-colored handbag with a chain strap.';
                    break;
                case 'maroon_plaid_skirt_combo':
                    outfitText = `She wears a preppy and professional outfit. A short maroon blazer is layered over a beige button-up shirt, paired with a high-waisted skirt in a cream and brown plaid pattern. She wears tall, dark brown leather boots${jewelryText}${extra}.`;
                    break;
                default:
                    outfitText = `She wears an elegant professional outfit${jewelryText}${extra}.`;
            }
            break;

        case 'Luxe & Chic Style':
            switch (form.luxeChicStyle) {
                case 'sheer_blouse_jeans':
                    outfitText = `She wears a chic and modern outfit featuring a sheer, belted brown organza blouse with voluminous sleeves, paired with classic high-waisted, straight-leg blue jeans${jewelryText}${extra}.`;
                    propsText = 'She carries a designer monogram tote bag and holds a laptop.';
                    break;
                case 'burgundy_cape_dress':
                    outfitText = `She wears an incredibly elegant and dramatic floor-length, form-fitting burgundy dress. The dress has a high turtleneck and features a stunning, flowing cape that drapes over her shoulders${jewelryText}${extra}.`;
                    propsText = 'She holds a small, glittering gold handbag with a structured handle.';
                    break;
                case 'printed_turtleneck_skirt':
                    outfitText = `She wears a sophisticated outfit pairing a sleek black turtleneck top with a striking black and gold chain-link print, with a high-waisted, pleated A-line midi skirt in a rich brown, cinched with a matching belt${jewelryText}${extra}.`;
                    propsText = 'She holds a classic quilted brown leather handbag with a chain strap.';
                    break;
                case 'cream_jacket_black_trousers':
                    outfitText = `She wears a minimalist and luxurious outfit featuring a black turtleneck and black wide-leg trousers, elegantly layered with a cropped, cream-colored wrap jacket with wide lapels${jewelryText}${extra}.`;
                    propsText = 'She holds a small, structured white handbag.';
                    break;
                case 'brown_slip_dress_blazer':
                    outfitText = `She wears a timeless and sophisticated ensemble consisting of a simple brown square-neck A-line dress, layered under a classic black tuxedo-style blazer${jewelryText}${extra}.`;
                    propsText = 'She carries a large, structured brown leather tote bag.';
                    break;
                case 'pink_fur_jacket_leather_pants':
                    outfitText = `She wears a bold and glamorous outfit, featuring a vibrant, hot pink faux fur jacket, a simple black long-sleeve top, and sleek black faux leather leggings${jewelryText}${extra}.`;
                    break;
                case 'brown_suede_monochrome':
                    outfitText = `She wears a luxurious monochromatic brown outfit. It consists of a strapless, knee-length dress in a rich brown suede-like fabric, paired with a matching long duster coat${jewelryText}${extra}.`;
                    break;
                case 'brown_faux_fur_coat_beige_dress':
                    outfitText = `She wears a luxe and cozy outfit, featuring a long, plush brown faux fur coat with a belt, layered over a simple, long-sleeve beige bodycon dress${jewelryText}${extra}.`;
                    break;
                case 'beige_fur_coat_snakeskin_boots':
                    outfitText = `She wears a trendy and luxurious outfit. A glamorous beige-colored faux fur coat is draped over a simple cream-colored ribbed dress, paired with statement-making snakeskin-patterned ankle boots${jewelryText}${extra}.`;
                    break;
                case 'cream_fur_monochrome':
                    outfitText = `She wears a dreamy, all-white winter wonderland outfit. A cream-colored jacket with plush faux fur trim on the hood, cuffs, and hem is tied with a bow at the waist. It's paired with a form-fitting ribbed halter-neck dress and matching furry cream-colored boots${jewelryText}${extra}.`;
                    break;
                case 'camel_coat_black_dress':
                    outfitText = `She wears a timeless and sophisticated outfit, pairing a classic, long camel-colored wool coat with an elegant black long-sleeve midi dress. She wears black gloves${jewelryText}${extra}.`;
                    propsText = 'She carries a chic beige handbag.';
                    break;
                case 'red_coat_white_dress':
                    outfitText = `She wears a stunning and elegant outfit, featuring a long, vibrant red double-breasted wool coat, layered over a pristine white strapless dress${jewelryText}${extra}.`;
                    propsText = 'She wears classic red stiletto heels and carries a red handbag with a silk scarf tied to it.';
                    break;
                case 'camel_coat_leather_pants':
                    outfitText = `She wears a high-fashion, chic outfit. A classic camel-colored wool coat is belted at the waist and paired with a brown ribbed turtleneck sweater and straight-leg brown leather trousers. She wears a designer logo scarf${jewelryText}${extra}.`;
                    propsText = 'She carries a tiny, structured brown handbag.';
                    break;
                case 'fur_trim_cape':
                    outfitText = `She wears an exceptionally luxurious camel-colored cashmere cape with voluminous, plush light brown fox fur trim along the opening and cuffs${jewelryText}${extra}.`;
                    break;
                case 'olive_fur_coat_leather_pants':
                    outfitText = `She wears an edgy and chic outfit. A long, olive green faux fur coat is belted at the waist and layered over a cropped white cable-knit sweater with ruffled sleeves, paired with sleek black faux leather leggings${jewelryText}${extra}.`;
                    break;
                case 'fur_vest_leather_pants':
                    outfitText = `She wears a luxe and edgy outfit, featuring a thick, natural-toned fur vest over a simple black long-sleeve top, paired with textured black leather-like skinny pants${jewelryText}${extra}.`;
                    break;
                case 'white_cropped_fur_jacket':
                    outfitText = `She wears a chic and modern winter outfit. A cropped, fluffy white faux fur jacket is paired with a form-fitting, long-sleeve beige ribbed midi dress${jewelryText}${extra}.`;
                    break;
                default:
                    outfitText = `She wears a luxe and chic outfit${jewelryText}${extra}.`;
            }
            break;

        case 'Themed Costume':
            if (form.themedCostume === 'Ice Princess Gown') {
                outfitText = `She wears a magnificent ice princess ballgown in shades of periwinkle and silver, featuring a structured bustier, fur-trimmed shoulders, and long sleeves adorned with sparkling ice crystals. She wears a prominent matching crystal necklace and earrings${extra}.`;
                propsText = 'She holds her hands together, showcasing elegant matching gloves with crystal details.';
                finalBackground = 'a grand ice palace ballroom';
                finalLighting = 'shimmering crystal light';
            } else if (form.themedCostume && form.themedCostume !== 'none') {
                 const costumeName = form.themedCostume.replace(' (Halloween)', '');
                outfitText = `She is dressed in a beautiful ${costumeName} costume${jewelryText}${extra}.`;
            }
            break;

        case 'Detailed Outfit':
        default:
             if (form.outfitStyle === 'Christmas matching pajamas') {
                outfitText = `She wears a cute set of ${colorPrefix}Christmas matching pajamas${jewelryText}${extra}.`;
            } else {
                const top = form.topDescription === 'none' ? 'a stylish top' : form.topDescription;
                const bottom = form.bottomDescription === 'none' ? 'fashionable bottoms' : form.bottomDescription;
                
                if (form.topDescription !== 'none') {
                   outfitText = `She wears ${colorPrefix}${top} and ${bottom}${jewelryText}${extra}.`;
                } else {
                   outfitText = `She wears a ${colorPrefix}${top} and ${bottom}${jewelryText}${extra}.`;
                }
            }
            break;
    }
    
    const artStyle = form.style === 'semi-realistic airbrushed' ? 'Visual development art' : form.style;
    
    let eyewearText = '';
    if (form.eyeType !== 'none') {
      const shape = form.frameShape === 'rimless' ? 'rimless' : `${form.frameColor} ${form.frameShape}`;
      eyewearText = `, wearing stylish ${shape} ${form.eyeType}`;
    }

    const parts = [
        `Hips-up portrait, stunning digital painting and charming character design of a ${form.age}-year-old beautiful woman of ${form.ethnicity} ethnicity, featuring captivating, beautifully expressive ${form.eyeColor === 'none' ? 'dark brown' : form.eyeColor} eyes, full ${form.lipColor === 'none' ? 'glossy berry-pink' : form.lipColor} lips, and soft, radiant ${form.skinTone} skin${frecklesText} with subtle highlights${eyewearText}.`,
        `Her ${form.hairColor} hair is styled in ${form.hairDescription}${hairAccessoryText}${headwearText}.`,
    ];

    if (outfitText) {
        parts.push(outfitText);
    }
    
    if (nailText) {
        parts.push(nailText);
    }

    if (propsText) {
        parts.push(propsText);
    } else {
        parts.push('She has her hands gently clasped in front of her.');
    }

    const sceneParts = [];
    if (finalBackground && finalBackground !== 'none') {
        sceneParts.push(`Background: ${finalBackground}.`);
    }

    if (finalLighting && finalLighting !== 'none') {
        sceneParts.push(`The scene is illuminated with ${finalLighting}.`);
    }
    
    if (sceneParts.length > 0) {
        parts.push(sceneParts.join(' '));
    }
    
    parts.push(`Art Style: ${artStyle}, children's animated movie aesthetic, hips-up portrait, directly facing the viewer, intricate details, luminous, character design, highly detailed illustration, vibrant colors, soft glow, charming expression.`);

    return parts.join(' ').replace(/\. \./g, '.').replace(/\s\s+/g, ' ').trim();
};import { FormData } from '../types';
import { WORD_BANK, ADVANCED_COORDINATION, initialFormData, PLANNER_THEMES, SKIN_TONES_BY_ETHNICITY, COLOR_PALETTES } from '../constants';

const randomFrom = <T,>(arr: T[]): T => arr[Math.floor(Math.random() * arr.length)];
const nonNone = (arr: string[] | undefined) => (arr || []).filter(i => i !== 'none');

const SKIN_TONE_TO_ETHNICITIES: { [key: string]: string[] } = {};
for (const ethnicity in SKIN_TONES_BY_ETHNICITY) {
    for (const tone of SKIN_TONES_BY_ETHNICITY[ethnicity]) {
        if (!SKIN_TONE_TO_ETHNICITIES[tone]) {
            SKIN_TONE_TO_ETHNICITIES[tone] = [];
        }
        if (!SKIN_TONE_TO_ETHNICITIES[tone].includes(ethnicity)) {
            SKIN_TONE_TO_ETHNICITIES[tone].push(ethnicity);
        }
    }
}

export const getRandomizedForm = (): FormData => {
    const newForm = { ...initialFormData };
    
    const selectedThemeKey = randomFrom(ADVANCED_COORDINATION.themes);
    const themeData = ADVANCED_COORDINATION.perfectCombinations[selectedThemeKey as keyof typeof ADVANCED_COORDINATION.perfectCombinations];

    if (!themeData) {
        // Fallback for themes without detailed combinations
        const palette = randomFrom(COLOR_PALETTES);
        newForm.hairColor = randomFrom(palette.hair);
        newForm.eyeColor = randomFrom(palette.eyes);
        newForm.lipColor = randomFrom(palette.lips);
        newForm.eyeshadowColors = randomFrom(palette.eyeshadow);
        newForm.outfitStyle = randomFrom(palette.outfitStyle);
        newForm.topDescription = randomFrom(palette.tops);
        newForm.bottomDescription = randomFrom(palette.bottoms);

        const randomEthnicity = randomFrom(nonNone(WORD_BANK.ethnicity)) || 'European';
        newForm.ethnicity = randomEthnicity;
        const compatibleTones = SKIN_TONES_BY_ETHNICITY[randomEthnicity] || [];
        if (compatibleTones.length > 0) {
            newForm.skinTone = randomFrom(compatibleTones);
        }
        return newForm;
    }

    newForm.outfitCategory = themeData.outfitCategory;

    // Handle themes with specific, highly-curated character combos
    if ('specificCombos' in themeData) {
        const perfectCombo = randomFrom(themeData.specificCombos);
        Object.assign(newForm, perfectCombo);
        newForm.outfitStyle = perfectCombo.outfit;
        newForm.topDescription = perfectCombo.top;
        newForm.bottomDescription = perfectCombo.bottom;
        newForm.hairDescription = randomFrom(themeData.hairStyles || []);
        newForm.sceneDescription = randomFrom(themeData.scenes || []);
        if (themeData.skinTones && themeData.skinTones.length > 0) {
            newForm.skinTone = randomFrom(themeData.skinTones);
        }
        
        // Add eyewear for specific themes
        if (['vintage', 'cyberpunk', 'sporty'].includes(selectedThemeKey) && Math.random() < 0.4) {
            newForm.eyeType = randomFrom(nonNone(WORD_BANK.eyeType)) || 'eye glasses';
            newForm.frameShape = randomFrom(nonNone(WORD_BANK.frameShape)) || 'round';
            newForm.frameColor = randomFrom(nonNone(WORD_BANK.frameColor)) || 'black';
        } else {
            newForm.eyeType = 'none';
        }
    } else {
        // For all other themes, use a Smart Color Palette for variety and coherence
        const palette = randomFrom(COLOR_PALETTES);
        newForm.hairColor = randomFrom(palette.hair);
        newForm.eyeColor = randomFrom(palette.eyes);
        newForm.lipColor = randomFrom(palette.lips);
        newForm.eyeshadowColors = randomFrom(palette.eyeshadow);

        // Handle theme-specific outfit logic
        if (['winter', 'autumn'].includes(selectedThemeKey)) {
             if(selectedThemeKey === 'autumn') {
                 newForm.layeredOuterwear = randomFrom(nonNone(WORD_BANK.layeredOuterwear)?.filter(i => i.includes('(Autumn)'))) || 'corduroy jacket (Autumn)';
                 newForm.layeredTop = randomFrom(nonNone(WORD_BANK.layeredTop)?.filter(i => i.includes('(Autumn)'))) || 'warm flannel shirt (Autumn)';
             } else { // Winter
                newForm.layeredOuterwear = randomFrom(nonNone(WORD_BANK.layeredOuterwear)?.filter(i => !i.includes('(Autumn)'))) || 'puffer coat';
                newForm.layeredTop = randomFrom(nonNone(WORD_BANK.layeredTop)?.filter(i => !i.includes('(Autumn)'))) || 'cozy knitted sweater';
            }
            newForm.layeredScarf = randomFrom(nonNone(WORD_BANK.layeredScarf)) || 'knitted scarf';
            newForm.layeredHat = randomFrom(nonNone(WORD_BANK.layeredHat)) || 'knitted beanie';
        } else if (selectedThemeKey === 'chicWinter') {
            newForm.outfitCategory = 'Chic Winter Outfit';
            newForm.chicWinterOutfit = randomFrom(nonNone(WORD_BANK.chicWinterOutfit)) || 'leather_shearling_combo';
            const monoPalette = COLOR_PALETTES.find(p => p.name === 'Monochrome Chic') || palette;
            newForm.hairColor = randomFrom(['platinum blonde', 'golden blonde', 'white blonde']);
            newForm.hairDescription = randomFrom(['long flowing', 'beach waves', 'side swept']);
            newForm.eyeColor = randomFrom(monoPalette.eyes);
            newForm.lipColor = randomFrom(monoPalette.lips);
            newForm.eyeshadowColors = randomFrom(monoPalette.eyeshadow);
        } else if (selectedThemeKey === 'chicStreet') {
            newForm.outfitCategory = 'Chic Street Style';
            newForm.chicStreetStyle = randomFrom(nonNone(WORD_BANK.chicStreetStyle)) || 'plaid_coat_turtleneck';
            if (Math.random() > 0.5) {
                newForm.headwear = 'classic beret';
            }
        } else if (selectedThemeKey === 'chicAutumn') {
            newForm.outfitCategory = 'Chic Autumn Outfit';
            newForm.chicAutumnOutfit = randomFrom(nonNone(WORD_BANK.chicAutumnOutfit)) || 'knit_leather_combo';
            const autumnPalette = COLOR_PALETTES.find(p => p.name === 'Earthy Autumn') || palette;
            newForm.hairColor = randomFrom(autumnPalette.hair);
            newForm.eyeColor = randomFrom(autumnPalette.eyes);
            newForm.lipColor = randomFrom(autumnPalette.lips);
            newForm.eyeshadowColors = randomFrom(autumnPalette.eyeshadow);
        } else if (selectedThemeKey === 'businessChic') {
            newForm.outfitCategory = 'Business Chic Outfit';
            newForm.businessChicOutfit = randomFrom(nonNone(WORD_BANK.businessChicOutfit)) || 'red_blazer_dress';
            const monoPalette = COLOR_PALETTES.find(p => p.name === 'Monochrome Chic') || palette;
            newForm.hairColor = randomFrom(['jet black', 'dark brown', 'chocolate brown']);
            newForm.hairDescription = randomFrom(['sleek bob', 'high ponytail', 'long flowing', 'side swept']);
            newForm.eyeColor = randomFrom(monoPalette.eyes);
            newForm.lipColor = randomFrom(['classic red', 'nude beige', 'deep plum']);
            newForm.eyeshadowColors = randomFrom(monoPalette.eyeshadow);
        } else if (selectedThemeKey === 'elegantProfessional') {
            newForm.outfitCategory = 'Elegant Professional Style';
            newForm.elegantProfessionalStyle = randomFrom(nonNone(WORD_BANK.elegantProfessionalStyle)) || 'white_blazer_white_trousers';
            const monoPalette = COLOR_PALETTES.find(p => p.name === 'Monochrome Chic') || palette;
            newForm.hairColor = randomFrom(['jet black', 'dark brown', 'chocolate brown', 'ash blonde', 'platinum blonde']);
            newForm.hairDescription = randomFrom(['sleek bob', 'high ponytail', 'long flowing', 'side swept', 'messy bun']);
            newForm.eyeColor = randomFrom(monoPalette.eyes);
            newForm.lipColor = randomFrom(['classic red', 'nude beige', 'deep plum', 'rose pink']);
            newForm.eyeshadowColors = randomFrom(['soft brown', 'smoky black', 'champagne gold']);
        } else if (selectedThemeKey === 'luxeChic') {
            newForm.outfitCategory = 'Luxe & Chic Style';
            newForm.luxeChicStyle = randomFrom(nonNone(WORD_BANK.luxeChicStyle)) || 'sheer_blouse_jeans';
            const palette = randomFrom([
                COLOR_PALETTES.find(p => p.name === 'Monochrome Chic'),
                COLOR_PALETTES.find(p => p.name === 'Earthy Autumn')
            ].filter(p => p) as any[]);
            newForm.hairColor = randomFrom(palette.hair);
            newForm.eyeColor = randomFrom(palette.eyes);
            newForm.lipColor = randomFrom(palette.lips);
            newForm.eyeshadowColors = randomFrom(palette.eyeshadow);
            newForm.hairDescription = randomFrom(['sleek bob', 'long flowing', 'side swept', 'elegant updo']);
        } else if (selectedThemeKey === 'summer') {
            newForm.summerOutfit = randomFrom(nonNone(WORD_BANK.summerOutfit)) || 'boho chic sundress';
        } else if (selectedThemeKey === 'christmas') {
            const christmasOutfits = nonNone(WORD_BANK.christmasOutfit).filter(o => o !== 'ugly Christmas sweater outfit' && o !== 'elegant holiday party dress');
            newForm.christmasOutfit = randomFrom(christmasOutfits);
            if (newForm.christmasOutfit === 'stylish Christmas sweater') {
                newForm.headwear = 'Santa hat';
                newForm.hairDescription = randomFrom(['twin pigtails', 'loose curls', 'side swept']);
            } else if (newForm.christmasOutfit === 'cozy Christmas pajama set') {
                newForm.hairDescription = randomFrom(['messy bun', 'high ponytail', 'braided crown']);
            }
             if (newForm.christmasOutfit === 'winter puffer jacket and skirt') {
                newForm.hairColor = randomFrom(['jet black', 'dark brown', 'ash blonde']);
                newForm.hairDescription = randomFrom(['high ponytail', 'long flowing', 'straight with bangs']);
            }
        } else if (selectedThemeKey === 'valentines') {
            newForm.valentinesOutfit = randomFrom(nonNone(WORD_BANK.valentinesOutfit)) || 'romantic cocktail dress';
        } else if (selectedThemeKey === 'indian' && 'indianOutfits' in themeData) {
            newForm.indianOutfit = randomFrom(themeData.indianOutfits || []);
            newForm.skinTone = randomFrom(themeData.skinTones || []);
            newForm.hairDescription = randomFrom(themeData.hairStyles || []);
            newForm.ethnicity = 'Indian'; // Indian outfits should have Indian ethnicity
        } else if (['fantasy', 'halloween'].includes(selectedThemeKey) && 'themedCostumes' in themeData) {
            newForm.themedCostume = randomFrom(themeData.themedCostumes || []);
            if (selectedThemeKey === 'fantasy' && newForm.themedCostume !== 'Ice Princess Gown') newForm.headwear = 'sparkly tiara'; 
            if (newForm.themedCostume === 'Ice Princess Gown') {
                newForm.hairColor = randomFrom(['platinum blonde', 'silver gray', 'sky blue']);
                newForm.hairDescription = randomFrom(['braided crown', 'space buns', 'twisted updo']);
            }
        } else if (selectedThemeKey === 'formal' && 'gowns' in themeData) {
            newForm.gownStyle = randomFrom(themeData.gowns || []);
            newForm.hairDescription = randomFrom(themeData.hairStyles || []);
        } else if (selectedThemeKey === 'planner' && 'categories' in themeData) {
            const randomCategoryKey = randomFrom(Object.keys(PLANNER_THEMES));
            const randomPlannerOptions = PLANNER_THEMES[randomCategoryKey];
            const randomPlanner = randomFrom(randomPlannerOptions);
            newForm.plannerCategory = randomCategoryKey;
            newForm.plannerType = randomPlanner.value;
            newForm.plannerPropCombination = randomPlanner.prop;
            newForm.plannerPalette = randomFrom(nonNone(WORD_BANK.plannerPalette)) || 'main';
            newForm.hairDescription = randomFrom(themeData.hairStyles || []);
        }
    }

    // Final Validation and Correction for Ethnicity/SkinTone
    const isComboValid = (SKIN_TONES_BY_ETHNICITY[newForm.ethnicity] || []).includes(newForm.skinTone);

    if (!isComboValid) {
        const compatibleEthnicities = SKIN_TONE_TO_ETHNICITIES[newForm.skinTone];
        if (compatibleEthnicities && compatibleEthnicities.length > 0) {
            newForm.ethnicity = randomFrom(compatibleEthnicities);
        } else {
            // Fallback if skin tone is somehow invalid for all ethnicities
            const randomEthnicity = randomFrom(nonNone(WORD_BANK.ethnicity)) || 'European';
            newForm.ethnicity = randomEthnicity;
            const compatibleTones = SKIN_TONES_BY_ETHNICITY[randomEthnicity] || [];
            if (compatibleTones.length > 0) {
                newForm.skinTone = randomFrom(compatibleTones);
            }
        }
    }
    
    // For themes that used palettes but didn't set ethnicity, set it now
    if (!('specificCombos' in themeData) && selectedThemeKey !== 'indian') {
        const randomEthnicity = randomFrom(nonNone(WORD_BANK.ethnicity)) || 'European';
        newForm.ethnicity = randomEthnicity;
        const compatibleTones = SKIN_TONES_BY_ETHNICITY[randomEthnicity] || [];
         if (compatibleTones.length > 0) {
            newForm.skinTone = randomFrom(compatibleTones);
        }
    }


    // Handle Nail Style based on theme
    const themedNails = ['glamorous', 'formal', 'planner', 'valentines', 'indian', 'christmas'];
    if (themedNails.includes(selectedThemeKey)) {
         newForm.nailStyle = randomFrom(nonNone(WORD_BANK.nailStyle)) || 'manicured nude nails';
    } else if (Math.random() < 0.3) { // 30% chance for other themes
         newForm.nailStyle = randomFrom(nonNone(WORD_BANK.nailStyle)) || 'manicured nude nails';
    } else {
         newForm.nailStyle = 'none';
    }

    // Special case: if wearing gloves, no nails needed.
    if (newForm.outfitCategory === 'Winter Wear' && newForm.layeredGloves !== 'none') {
        newForm.nailStyle = 'none';
    }
    if (newForm.themedCostume === 'Ice Princess Gown' || newForm.christmasOutfit === 'Elegant Winter Gown') {
        newForm.nailStyle = 'none';
    }


    // Add freckles and jewelry randomly
    if (Math.random() < 0.4) {
        newForm.freckles = randomFrom(nonNone(WORD_BANK.freckles)) || 'soft freckles';
    }
    if (Math.random() < 0.3) {
        newForm.jewelry = randomFrom(nonNone(WORD_BANK.jewelry)) || 'a delicate gold necklace';
    }


    newForm.age = randomFrom(['20', '22', '25']);
    return newForm;
};// Fix: Removed circular import of FormData from './types' which was causing a name collision.
export interface FormData {
  outfitCategory: string;
  skinTone: string;
  ethnicity: string;
  age: string;
  lipColor: string;
  eyeColor: string;
  eyelinerStyle: string;
  eyeshadowColors: string;
  nailStyle: string;
  eyeType: string;
  frameShape: string;
  frameColor: string;
  hairColor: string;
  hairDescription: string;
  hairHighlights: string;
  hairAccessory: string;
  outfitStyle: string;
  outfitColor: string;
  topDescription: string;
  bottomDescription: string;
  indianOutfit: string;
  headwear: string;
  plannerCategory: string;
  plannerType: string;
  plannerPalette: string;
  plannerPropCombination: string;
  layeredOuterwear: string;
  layeredTop: string;
  layeredScarf: string;
  layeredHat: string;
  layeredGloves: string;
  gownStyle: string;
  themedCostume: string;
  summerOutfit: string;
  christmasOutfit: string;
  valentinesOutfit: string;
  chicAutumnOutfit: string;
  chicWinterOutfit: string;
  chicStreetStyle: string;
  businessChicOutfit: string;
  elegantProfessionalStyle: string;
  luxeChicStyle: string;
  freckles: string;
  jewelry: string;
  extraDescription: string;
  style: string;
  sceneDescription: string;
  lightingDescription: string;
}

export interface Option {
  value: string;
  label: string;
}

export interface ColorPalette {
  name: string;
  hair: string[];
  eyes: string[];
  lips: string[];
  eyeshadow: string[];
  outfitStyle: string[];
  tops: string[];
  bottoms: string[];
}gramPromptGenerator
