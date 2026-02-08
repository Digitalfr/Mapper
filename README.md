# Mapper

## The Ultimate Stealth Kernel Mapper

DigiMapper is a premier, custom kernel mapping solution designed for absolute stealth and evasion against modern anti-cheat systems (EAC, BattlEye, Ricochet, Vanguard). Built from the ground up to eliminate detection vectors, it provides a seamless and undetectable driver loading experience.

### 🛡️ Enhanced Stealth & Evasion

1.  **State-of-the-Art Design**:
    *   **Unique Architecture**: Utilizing a custom `DriverController` and `DigiMapper` core, preventing signature-based detection common in public tools.
    *   **Clean References**: No identifiable strings or function names that could flag the executable.

2.  **Advanced Trace Removal**:
    *   **ArtifactCleaner**: Aggressive cleanup routines remove all execution traces.
    *   **Prefetch Wiping**: Automatically targets and wipes `DIGIMAPPER*.pf` files to remove forensic evidence.
    *   **WdFilter Cleaning**: Improved routines to clear the `WdFilter` driver list, preventing Windows Defender from logging the driver load.
    *   **Kernel Structure Cleanup**: Automatically clears `PiDDBCacheTable`, `KernelHashBucketList`, and `MmUnloadedDrivers` to hide traces of kernel activity.

3.  **Forensic Countermeasures**:
    *   **Secure File Deletion**: Implements a DoD 5220.22-M style multi-pass overwrite (Zeroes, Ones, Random) before deleting the driver file from disk. This prevents forensic recovery tools like Recuva or EnCase from retrieving the driver file.
    *   **Timestamp Stomping**: Resets file timestamps to zero before deletion.
    *   **Randomized Filenames**: The mapped driver is renamed to a random string before deletion to scramble MFT entries.

4.  **Runtime Obfuscation**:
    *   **No Console Logging**: All console output can be disabled via `DISABLE_OUTPUT`, preventing debug strings from being captured by external monitoring tools or appearing in system logs.
    *   **Randomized Pool Tags**: Memory allocations in the kernel use randomized tags instead of fixed strings, making it impossible to track memory usage back to the mapper.
    *   **Polymorphic Shellcode**: The shellcode used for kernel execution includes random NOP sleds to vary the byte signature of the injected code.

### 🚀 Technical Improvements

*   **Modern C++ Standards**: Built using modern C++ practices for superior stability and performance.
*   **Modular Architecture**: Split into `DriverController`, `ServiceManager`, `PEParser`, and `Utility` modules for easier maintenance and future updates.
*   **Custom Entry Point**: Uses a custom callback system for pre-entry customization, allowing for more flexible driver initialization.

### Comparisons

| Feature | Public Mappers | DigiMapper |
| :--- | :--- | :--- |
| **Namespace Naming** | Flagged / Common | **Unique / Secure** |
| **String Signatures** | Easily Targeted | **Randomized / Custom** |
| **Trace Cleaning** | Basic | **Advanced (WdFilter, HashBucket, UnloadedDrivers)** |
| **File Deletion** | Standard Delete | **Secure Multi-Pass Overwrite** |
| **Allocation Tags** | Fixed | **Randomized** |
| **Console Output** | Verbose | **Silent / Optional** |

**DigiMapper is not just a mapper; it's a ghost.**
