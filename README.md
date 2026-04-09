# StudioAI: Generative AI Creative Suite

This repository contains the source code for StudioAI, a comprehensive Generative AI application built utilizing Stable Diffusion models. Developed as a final submission project, this application provides an interactive web interface for generating, modifying, and expanding images leveraging state-of-the-art machine learning models. 

The software architecture is designed to accommodate seamless image synthesis, specifically focusing on Text-to-Image Generation, Inpainting, and Outpainting capabilities, effectively giving users a virtual studio to materialize their imagination.

---

## Technical Stack and Dependencies

The system integrates a variety of modern frameworks and libraries to achieve robust generative performance and provide an accessible user interface.

*   **PyTorch**: Serves as the foundational deep learning framework, managing tensor operations and overseeing the execution of neural networks on Graphics Processing Units (GPUs).
*   **Hugging Face Diffusers**: A library abstracting the complexity of utilizing diffusion models. It provides the pipelines (`StableDiffusionPipeline` and `StableDiffusionInpaintPipeline`) necessary for loading pre-trained model weights efficiently.
*   **Streamlit**: The core framework utilized to construct the frontend application. Streamlit translates Python scripts into interactive, data-driven web applications without requiring traditional web development expertise.
*   **Streamlit Drawable Canvas**: A specialized component integrated into the frontend that affords users the ability to draw free-hand shapes or masks over existant images directly within their browser.
*   **Pillow (PIL) & NumPy**: Indispensable utilities for image manipulation. PIL handles operations like resizing, filtering, pasting, and converting color spaces, whereas NumPy is utilized to manipulate raw pixel array data necessary for mask extraction.
*   **PyNgrok**: A tool that exposes local servers behind NATs and firewalls to the public internet over secure tunnels. It enables the Streamlit interface, running locally or on a virtual machine (like Google Colab), to be accessible via a public URL.

---

## Core System Architecture

To understand how the application processes requests, consider the following high-level architectural view. The interface captures user parameters and dispatches them to specialized Stable Diffusion pipelines.

```mermaid
graph TD
    UI[Streamlit Web Interface] --> Gen[Generation Module]
    UI --> Edit[Editing Module]
    
    Gen --> T2I[Text-to-Image Pipeline]
    Edit --> Inp[Inpainting Engine]
    Edit --> Outp[Outpainting Engine]
    
    T2I --> SD15[runwayml/stable-diffusion-v1-5]
    Inp --> SDInp[runwayml/stable-diffusion-inpainting]
    Outp --> SDInp
    
    SD15 --> Result[Rendered Output]
    SDInp --> Result
```

## Functional Capabilities and Inner Workings

### 1. Text-to-Image Generation

The generation module serves as the primary gateway for users to transform textual descriptions into visual representations. 

#### How it works:
Users supply a primary prompt detailing the desired illustration and a negative prompt specifying elements to omit. The application initializes a PyTorch pseudo-random number generator utilizing a user-defined seed to assure reproducibility. The inputs, alongside configuration parameters like guidance scale (Classifier-Free Guidance) and the sequence length (Inference Steps), are forwarded to the Stable Diffusion v1.5 model. Support for interchangeable schedulers (such as Euler Ancestral, DPM++, and DDIM) enables users to experiment with different denoising strategies.

```mermaid
sequenceDiagram
    participant User
    participant Frontend as Streamlit Interface
    participant PyTorch as Device & Generator
    participant SD as Stable Diffusion Pipeline

    User->>Frontend: Input Text Prompts & Configurations
    Frontend->>PyTorch: Establish Seed & Scheduler Context
    Frontend->>SD: Transmit Prompts, Steps, and Scale
    SD-->>PyTorch: Iterative Denoising Process
    SD-->>Frontend: Output Synthesized Images Array
    Frontend-->>User: Display Formatted Gallery
```

### 2. Inpainting (Object Modification)

Inpainting empowers users with extreme precision to alter specific regions within an existing image while preserving the surrounding composition.

#### How it works:
This feature utilizes the Streamlit Drawable Canvas element to map user mouse gestures over an image. Once painted, the application extracts the alpha channel of the canvas data utilizing NumPy arrays, transforming the strokes into a binary mask (where white represents the editable region and black signifies preserved pixels). The mask might undergo a dilation or sharpening filter utilizing PIL to assure crisp boundaries. The original image, the computed mask, and a new textual prompt are subsequently routed to the Stable Diffusion Inpainting pipeline to reconstruct the masked area seamlessly.

```mermaid
graph LR
    Source[Base Image] --> Canvas[Interactive Canvas]
    Canvas --> UserAction[User Defines Mask Region]
    UserAction --> ExtractAlpha[Isolate Alpha Channel via NumPy]
    ExtractAlpha --> Binarize[Binarize & Filter Mask]
    
    Source --> InpaintPipe[Inpainting Diffuser]
    Binarize --> InpaintPipe
    Guidance[New Descriptive Prompt] --> InpaintPipe
    
    InpaintPipe --> FinalRender[Recontextualized Image]
```

### 3. Outpainting (Canvas Expansion)

Outpainting reverses the concept of inpainting by extending the boundaries of an image, imagining what exists outside the original frame based on the textual context provided.

#### How it works:
When outpainting is triggered, the program utilizes Pillow to generate a larger canvas, expanding the original dimensions by a predetermined pixel count. The original image is enlarged, significantly heavily blurred to act as an ambient background, and then the unaffected original image is pasted squarely in the center. An inverse mask is generated programmatically, shielding the central original image while exposing the newly created blurred borders. The Inpainting model effectively interprets the blurred edges and the user's "wide-angle" spatial prompt to synthesize coherent external surroundings.

```mermaid
graph TD
    Start[Original Source Image] --> Expand[Calculate Expanded Dimensions]
    Expand --> CanvasGen[Create Foundation Canvas]
    
    Start --> BlurBg[Resize & Apply Heavy Gaussian Blur]
    BlurBg --> CanvasGen
    
    Start --> LockCenter[Paste Original Unaltered Image to Center]
    LockCenter --> CanvasGen
    
    CanvasGen --> MaskGen[Programmatic Mask Generation]
    MaskGen --> RegionDef[Protect Center, Expose Borders]
    
    RegionDef --> Pipeline[Stable Diffusion Inpainting]
    Context[Wide-Context Text Prompt] --> Pipeline
    Pipeline --> Complete[Expanded Visual Environment]
```

---

## GPU Memory Management

Generating discrete imagery using Latent Diffusion Models imposes a substantial burden on hardware resources. A crucial mechanism built into this application addresses Variable Random Access Memory consumption. When the user requests a memory flush, the application invokes Python's built-in garbage collector to sweep unreferenced objects from RAM. Subsequently, it forces PyTorch to empty the CUDA caching allocator. This process minimizes the probability of out-of-memory exceptions during prolonged usage or batch inference execution.

---

## Conclusion

StudioAI acts as a cohesive bridge uniting complex structural algorithms with an intuitive design philosophy. By intertwining text-conditioning methodologies with sophisticated masking matrices, the application validates the transformative power of generative frameworks while remaining immensely approachable for non-technical users.
