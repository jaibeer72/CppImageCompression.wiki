```mermaid
classDiagram

class IImageData {
    + GetWidth() const: unsigned int
    + GetHeight() const: unsigned int
    + GetBitsPerPixel() const: unsigned int
    + SetWidth(unsigned int): void
    + SetHeight(unsigned int): void
    + SetBitsPerPixel(unsigned int): void
    + SetPixelData(std::vector<Pixel32>): void
    + WritePixelDataToFile(const std::string &): void
    + GetPixels() const: const std::vector<Pixel32>
}

class AImageData {
    - unsigned int width
    - unsigned int height
    - unsigned int bitsPerPixel
    - std::vector<Pixel32> pixelData
    + GetWidth() const: unsigned int
    + GetHeight() const: unsigned int
    + GetBitsPerPixel() const: unsigned int
    + SetWidth(unsigned int): void
    + SetHeight(unsigned int): void
    + SetBitsPerPixel(unsigned int): void
    + SetPixelData(std::vector<Pixel32>): void
    + WritePixelDataToFile(const std::string &): void
    + GetPixels() const: const std::vector<Pixel32>
}

class TGAImageData {
    - Header header
    + static CreateTGAImage(const std::string &): std::unique_ptr<TGAImageData>
    + WritePixelDataToFile(const std::string &): void
}

class ImageData {
    + Create(const std::string &): std::unique_ptr<AImageData>
}

IImageData <|-- AImageData
AImageData <|-- TGAImageData
ImageData --> AImageData

```


