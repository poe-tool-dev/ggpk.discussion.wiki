As of patch 3.11.2 for Harvest preparing for the launch of Heist the distribution method and patching of Path of Exile changed from the previous monolithic `Content.ggpk` file to a system of multiple bundles more akin to what has previously been deployed for console game clients.

On Steam there are tens of thousands of bundle files each containing related assets which makes it easier for Steam to do its write-a-new-file type of atomic patching as files will be smaller. In the Standalone client the bundles are contained in a `Content.ggpk` with a "node count" of 3 but retaining the existing `PDIR` and `FILE` structure for patching.

## Bundle file format
Bundles start with a fixed header indicating among other things the total uncompressed size of the bundle and the total compressed size of payloads in the bundle. There's a list of sizes for the compressed chunks in the file, whose length sum up to the total compressed payload size.

A work-in-progress 010 Editor template for the bundle file:
```
uint32 uncompressed_size;
uint32 total_payload_size;
uint32 head_payload_size;
struct head_payload_t {
    enum <uint32> {Kraken_6 = 8, Mermaid_A = 9, Leviathan_C = 13 } first_file_encode;
    uint32 unk10;
    uint64 uncompressed_size2;
    uint64 total_payload_size2;
    uint32 block_count;
    uint32 uncompressed_block_granularity;
    uint32 unk28[4];
    uint32 block_sizes[block_count];
} head;
local int i <hidden=true>;
for (i = 0; i < head.block_count; ++i) {
    struct entry_t {
        byte data[head.block_sizes[i]];
    } entry;
}
```

At the end of the file are compressed blocks of varying sizes which when uncompressed are 256 KiB in size (matching the common value in the `block_granularity` header?), except for the last one which may be less.

Blocks start with a two-byte header like `8C 0C` and `8C 06`. These are Oodle headers for the Kraken and Leviathan compression methods. These are not exhaustive and include ones that have an uncompressed payload, but they all feed into Oodle.

The block boundaries do not correspond to any file boundaries, this information is contained elsewhere.

## Bundle index format
At the top level of the bundle tree there are two files beginning with underscores that of which contain all the bundle and file information: `_.index.bin` and `_.index.txt`.

The UTF-8 encoded text file contains more than half a million lines of path-like strings. Lines in the text index are either a bundle name or a full file path. The list of paths below a bundle name are the files in that bundle.