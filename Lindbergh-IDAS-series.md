## Game Setup (IDAS5 for example)
### 1. Download Kittentools and Micetools
  - [kittentools](https://github.com/project-sasayaki/kittentools/releases)
- [micetools](<https://github.com/project-sasayaki/mice-inid-release/releases>)
### 2. Download the Game
  - It's somewhere on the Internet, go find it yourself.
### 3. Download the Serverbox
  - It's somewhere on the Internet, go find it yourself.
### 4. Download and install Nvidia CG Toolkits 1.5.0019
- [Cg-1.5_Setup.exe](<https://developer.download.nvidia.com/cg/Cg_1.5/1.5.0/Cg-1.5_Setup.exe>).
**    - If you have any of Ringedge IDAS game installed, you can skip this step.**
### 5. Extract the Game, kittentools and micetools
  - Extract the game to any location, then extract kittentools and micetools (``mice.exe`` and ``mice.dll``) into the **game root directory**.
  - Copy ``cg.dll`` and ``cgGL.dll`` from ``C:\Program Files (x86)\NVIDIA Corporation\CG\bin`` or any RingEdge IDAS game root directory to ``<game root directory>``
    - For 32bit systems, those 2 dlls will be installed in ``C:\Program Files\NVIDIA Corporation\CG\bin``
  - Copy ``picodaemon.exe`` from any RingEdge IDAS game root directory to ``<game root directory>``

  - Run the game by command `kitten -b <elf_file_name>` and `mice -b picodaemon.exe -p` once to automatically generate configuration files of kittentools and micetools.
### 6. Extract the Serverbox
  - Extract the serverbox to any location separately, then extract kittentools into the **serverbox root directory**
  - Run `kitten -b <elf_file_name>` once to automatically generate the kittentools configuration files.
### 7. Edit the config
  - Edit the config file (``.\kitten\config.ini``) if needed.
### 8. Start the game
  - Always start the game by following order:
   1. Serverbox (Skip this if you're in feeling of lonely)
   2. Picodaemon.exe
   3. The game