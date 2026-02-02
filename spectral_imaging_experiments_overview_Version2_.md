
# Spectral Imaging Lab Experiments Guide

## Equipment Summary Table

| Manufacturer | Model | Spectral Range | Type | Typical Use |
|--------------|-------|-----------------|------|------------|
| Secim | FX | VNIR (400-1000 nm) | Snapshot | General purpose imaging |
| Secim | IQ | VNIR (400-1000 nm) | Snapshot | High-speed imaging |
| Headwall | Micro Series | VNIR/SWIR | Pushbroom/Snapshot | Industrial inspection |
| Resonon | Pika II | VNIR (400-1000 nm) | Snapshot | Field/Lab imaging |
| BaySpec | SPECTRAcube | VNIR (400-2500 nm) | Snapshot | Medical/Material analysis |
| Cubert | Ultris | VNIR (450-950 nm) | Snapshot | Compact, lightweight |
| Cubert | Firefleye | MWIR/LWIR (3-14 μm) | Thermal | Temperature/Thermal imaging |
| Hyspex | Neo | VNIR (400-1000 nm) | Snapshot | High sensitivity |
| IMEC | Snapshot | VNIR (400-700 nm) | Snapshot | Compact, snapshot |
| Telops | FAST | LWIR (8-14 μm) | Thermal | Thermal analysis |
| Spectral Cabinet | - | Multi-wavelength (UV-IR) | Controlled environment | Standardized testing |

---

## Beginner Lab Experiments

### **Phase 1: Equipment Familiarization (Week 1-2)**

#### **Experiment 1A: Basic Spectral Imaging Setup**
- **Equipment**: Any snapshot camera (e.g., Secim FX, Pika II, or Cubert Ultris)
- **Spectral Range**: VNIR (400-1000 nm)
- **Objective**: Learn software, data acquisition, and basic image processing
- **Sample**: Standard colorchecker chart
- **Tasks**:
  - Capture images at different exposure settings
  - Export spectral data
  - Plot spectral signatures
  - Compare RGB vs hyperspectral representation
- **Expected Outcome**:  Understand camera workflow and data format

#### **Experiment 1B: Understanding Spectral Signatures**
- **Equipment**: Secim IQ (high-speed) or Resonon Pika II
- **Spectral Range**:  VNIR (400-1000 nm)
- **Objective**: Learn how different materials have unique spectral signatures
- **Samples**: 
  - White paper
  - Black cloth
  - Green plant leaf
  - Red marker on white paper
- **Tasks**: 
  - Capture spectra of each sample
  - Extract spectral curves
  - Identify absorption/reflection peaks
  - Create a material library
- **Expected Outcome**:  Understand material identification basics

---

### **Phase 2: Forensic Sample Preparation (Week 3-4)**

#### **Experiment 2A: Bodily Fluid Detection (Simulated)**
- **Equipment**: Secim FX/IQ or Resonon Pika II (VNIR range)
- **Spectral Range**: 400-1000 nm
- **Objective**: Learn to detect biological markers non-invasively
- **Simulated Samples**:
  - Synthetic blood (food coloring + gelatin)
  - Synthetic saliva (starch solution)
  - Synthetic semen (protein solution)
  - Clean control surface (white paper)
- **Tasks**:
  - Capture reflectance spectra of each sample
  - Identify characteristic absorption bands
  - Create classification algorithm (spectral angle mapper)
  - Test on mixed/aged samples
- **Expected Outcome**:  Understand spectral differences in biological materials
- **Forensic Relevance**: Direct application to bloodstain detection

#### **Experiment 2B: Bruise Visualization Across Spectral Range**
- **Equipment**: Cubert Ultris or Hyspex Neo (high sensitivity VNIR)
- **Spectral Range**: 450-1000 nm
- **Objective**:  Visualize bruising at different wavelengths
- **Sample Preparation**:
  - Create artificial bruises on synthetic skin (beef/pork)
  - Or use high-quality photographs of actual bruises (with ethics approval)
- **Tasks**:
  - Image at different single wavelengths (500, 600, 700, 800, 900 nm)
  - Compare visibility at each wavelength
  - Create false-color composites
  - Estimate bruise age (color changes over time)
- **Expected Outcome**: Understand why different wavelengths reveal different injury information
- **Forensic Relevance**: Enhancement of injury documentation

#### **Experiment 2C: Hidden Injury Detection**
- **Equipment**:  Resonon Pika II or BaySpec SPECTRAcube
- **Spectral Range**: 400-1000 nm (or up to 2500 nm with BaySpec)
- **Objective**: Detect injuries/marks not visible to naked eye
- **Sample**:  Synthetic skin with concealed marks (bruises, scratches, ink marks)
- **Tasks**:
  - Compare visible RGB image to hyperspectral
  - Identify optimal wavelengths for each injury type
  - Create enhanced visualization using band ratios
  - Document contrast improvements
- **Expected Outcome**: Learn non-invasive injury detection
- **Forensic Relevance**: Reveals hidden evidence

---

### **Phase 3: Intermediate Analysis (Week 5-6)**

#### **Experiment 3A:  Thermal Imaging of Bodies (Simulated)**
- **Equipment**: Telops FAST or Cubert Firefleye (LWIR/MWIR)
- **Spectral Range**: 3-14 μm (thermal infrared)
- **Objective**: Understand thermal signatures and post-mortem changes
- **Sample**: Room-temperature mannequin or simulation model
- **Tasks**:
  - Image in different room temperatures
  - Identify hot spots (infection areas, inflammation)
  - Track thermal cooling patterns
  - Compare with ambient temperature
- **Expected Outcome**:  Understand thermal imaging for time-of-death estimation
- **Forensic Relevance**: Post-mortem interval determination

#### **Experiment 3B: Material Analysis Using Full Spectrum**
- **Equipment**:  BaySpec SPECTRAcube (VNIR + SWIR)
- **Spectral Range**: 400-2500 nm
- **Objective**: Comprehensive material characterization
- **Samples**:
  - Fibers from clothing
  - Soil samples
  - Paint chips
  - Glass fragments
- **Tasks**:
  - Capture full spectral range
  - Identify unique absorption features in SWIR
  - Create spectral databases
  - Perform matching/comparison
- **Expected Outcome**:  Understand trace evidence characterization
- **Forensic Relevance**:  Fiber and trace evidence analysis

#### **Experiment 3C: Controlled Spectral Cabinet Testing**
- **Equipment**: Spectral Cabinet (standardized lighting)
- **Spectral Range**: Full UV-IR range (controlled)
- **Objective**: Learn standardized imaging protocols
- **Samples**:  Any previous samples (under controlled conditions)
- **Tasks**:
  - Repeat previous experiments in controlled environment
  - Remove ambient light variables
  - Improve reproducibility
  - Create standardized protocols
- **Expected Outcome**: Understand importance of controlled conditions
- **Forensic Relevance**: Legal standards for evidence documentation

---

### **Phase 4: Advanced Applications (Week 7-8)**

#### **Experiment 4A: Decomposition Pattern Detection**
- **Equipment**:  Hyspex Neo (high sensitivity) or Cubert Ultris (compact for field)
- **Spectral Range**:  400-1000 nm
- **Objective**: Detect decomposition stages
- **Sample**: Animal model (with ethics approval) or high-quality reference images
- **Tasks**:
  - Image samples at different decomposition stages
  - Identify spectral changes in tissue/fluid
  - Track color changes quantitatively
  - Create decomposition timeline
- **Expected Outcome**:  Understand spectral changes during decomposition
- **Forensic Relevance**: Post-mortem interval and condition assessment

#### **Experiment 4B: Data Fusion (RGB + Thermal)**
- **Equipment**: VNIR camera (any) + Telops FAST or Firefleye
- **Spectral Range**: 400-1000 nm + 3-14 μm
- **Objective**: Combine visual and thermal information
- **Sample**: Complex forensic simulation
- **Tasks**:
  - Simultaneous VNIR and thermal capture
  - Register/align images
  - Fuse datasets
  - Create composite analysis
- **Expected Outcome**:  Understand multimodal imaging benefits
- **Forensic Relevance**: Comprehensive evidence documentation

#### **Experiment 4C:  Chemometric Analysis**
- **Equipment**: Any camera with spectral data export
- **Spectral Range**: Variable
- **Objective**: Learn principal component analysis (PCA) and classification
- **Sample**: Mixed biological samples from previous experiments
- **Tasks**: 
  - Export spectral data to Python/MATLAB
  - Perform PCA
  - Create spectral maps
  - Develop classification model (SAM, MLC)
  - Validate accuracy
- **Expected Outcome**:  Understand data analysis beyond visualization
- **Forensic Relevance**: Automated evidence classification

---

## Quick Reference:  Camera Selection by Experiment

| Experiment | Best Camera(s) | Why |
|-----------|----------------|-----|
| 1A - Setup | Secim FX/IQ | User-friendly, snapshot, VNIR |
| 1B - Signatures | Pika II, Hyspex Neo | High sensitivity for subtle differences |
| 2A - Bodily Fluids | Secim FX/IQ, BaySpec | VNIR optimal for biological detection |
| 2B - Bruises | Cubert Ultris, Hyspex Neo | High sensitivity to color variations |
| 2C - Hidden Injuries | Pika II, BaySpec | Broad VNIR range |
| 3A - Thermal | Telops FAST, Firefleye | Thermal infrared essential |
| 3B - Trace Evidence | BaySpec (SWIR available) | Extended range for material ID |
| 3C - Standardized | Spectral Cabinet | Controlled environment |
| 4A - Decomposition | Hyspex Neo, Ultris | Track color changes over time |
| 4B - Data Fusion | Any VNIR + Telops | Complementary ranges |
| 4C - Chemometrics | Any camera | Software-dependent |

---

## Safety & Ethics Considerations

- **Use simulated samples** for initial experiments (synthetic blood, food coloring)
- **Obtain ethics approval** before using real biological materials
- **Follow institutional protocols** for disposal of biological samples
- **Document all experiments** for regulatory compliance
- **Use UV-protective equipment** when working with UV spectroscopy
- **Thermal camera safety**:  Avoid direct eye exposure to laser pointer during alignment

---

## Recommended Progression

1. **Start with Experiment 1A & 1B** → Understand your equipment
2. **Move to Phase 2** → Begin forensic-specific applications
3. **Try multiple cameras** from your facility during Phase 2-3
4. **Advance to Phase 4** → More complex analysis

---

## Data Management Tips

- Create standardized naming conventions for experiments
- Store raw hyperspectral data in native formats (. bil, .hdr, .tif)
- Export processed images as PNG/TIFF for documentation
- Keep metadata (camera model, settings, date, time, sample description)
- Build a spectral library as you progress
