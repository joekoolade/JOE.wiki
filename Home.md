# What' Happening

April 23, 2021

We are booting the JOE image! This is a big step.

    BaseBaseRefCount_x86_64-osx % ../../scripts/ljoe_x86_64
    SeaBIOS (version rel-1.14.0-0-g155821a1990b-prebuilt.qemu.org)
    
    iPXE v1.0.0-591-g7aee315
    iPXE (http://ipxe.org) 00:03.0 CA00 PCI2.10 PnP PMM+07F91130+07F51130 CA00
    
    
    Booting from ROM..The Start
    MemoryManager: start=0x505d000 end=0x905d000 maxHeapSize=0x4000000
    vm internal error at:
    Thread # 1
    Bogus looking frame pointer: 0x25fbd20 not dumping stack
    ********************************************************************************
    *                      Abnormal termination of Jikes RVM                       *
    * Jikes RVM terminated abnormally indicating a problem in the virtual machine. *
    * Jikes RVM relies on community support to get debug information. Help improve *
    * Jikes RVM for everybody by reporting this error. Please see:                 *
    *                    http://www.jikesrvm.org/ReportingBugs/                    *
    ********************************************************************************
    EXIT  124
    Thread  1: VM.sysFail(): We're in a (likely) recursive call to VM.sysFail(),  2 deep
       sysFail was called with the message: vm internal error at:
    vm internal error at:
    Thread # 1
    Bogus looking frame pointer: 0x25fbbd8 not dumping stack
    ********************************************************************************
    *                      Abnormal termination of Jikes RVM                       *
    * Jikes RVM terminated abnormally indicating a problem in the virtual machine. *
    * Jikes RVM relies on community support to get debug information. Help improve *
    * Jikes RVM for everybody by reporting this error. Please see:                 *
    *                    http://www.jikesrvm.org/ReportingBugs/                    *
    ********************************************************************************
    Thread  1: VM.shutdown(): We're in a (likely) recursive call to VM.shutdown(),  2 deep
    
    EXIT  124
    Thread  1: VM.sysFail(): We're in a (likely) recursive call to VM.sysFail(),  3 deep
       sysFail was called with the message: vm internal error at:
    vm internal error at:
    Thread # 1
    Bogus looking frame pointer: 0x25fba90 not dumping stack
    ********************************************************************************
    *                      Abnormal termination of Jikes RVM                       *
    * Jikes RVM terminated abnormally indicating a problem in the virtual machine. *
    * Jikes RVM relies on community support to get debug information. Help improve *
    * Jikes RVM for everybody by reporting this error. Please see:                 *
    *                    http://www.jikesrvm.org/ReportingBugs/                    *
    ********************************************************************************
    Thread  1: VM.shutdown(): We're in a (likely) recursive call to VM.shutdown(),  3 deep
    
    EXIT  124
    Thread  1: VM.sysFail(): We're in a (likely) recursive call to VM.sysFail(),  4 deep
       sysFail was called with the message: vm internal error at:
    VM.dieAbruptlyRecursiveSystemTrouble(): Dying abruptly; we're stuck in a recursive shutdown/exit.
    EXIT  128
    QEMU 5.2.0 monitor - type 'help' for more information


April 18, 2021

Was working on fixing how Classpath was compiled and built but came to the realization that the project needed to resync with the latest JikesRVM release and transition over to OpenJDK6. This is happening here: [New JOE](https://github.com/joekoolade/JikesRVM). Current state of this is it can build a non-working boot image. This will only work on a Mac OSX machine (will get to building from linux later). I will be developing and working in this new forked repo until I get JOE running the Dining Philosophers again. Then I will transition that new code into the JOE repo.

January 26, 2021

Finally got the Trace class added. Still have not found my bug happening first garbage collection. But from the tracing, the issue is not with the interrupts. Will probably start adding traces to the GC next.

January 3, 2021

Crash is happening in `CharsetEncoder.encode(Ljava/nio/CharBuffer;)Ljava/nio/ByteBuffer;`

        Working Directory /Users/joe/github/JOE/jikesrvm-hg/target/BaseBaseRefCount_x86_64-osx/
        Processing RVM.map
        ## td 000000000451c4d8
        Thread 451c4d8 Plato index 5 slot 6
        fp 48b0c38 sp 48b0ba8
        ctxt fp 48b0c38 ip bb8 gprs 4527578
        048b0ba8: 0000000000001010 0000000000000008 ................
        048b0bb8: 0000000000000203 00000000048b0bd8 ................
        048b0bc8: 0000000000000000 00000000044cf298 ..........L.....
        048b0bd8: 0000000003097d27 0000000004473bd8 '}.......;G.....
        048b0be8: 0000000004473038 0000000004473bd8 80G......;G.....
        048b0bf8: 0000000000000002 0000000000000001 ................
        048b0c08: 00000000044cf298 000000000447b098 ..L.......G.....
        048b0c18: 00000000044cf208 0000000000000000 ..L.............
        048b0c28: 0000000000000000 000000000000062b ........+.......
        048b0c38: 00000000048b0cb8 00000000030981aa ................
        CharsetEncoder.encode(Ljava/nio/CharBuffer;)Ljava/nio/ByteBuffer;
        048b0cb8: String.getBytes(Ljava/nio/charset/Charset;)[B
        048b0d18: String.getBytes(Ljava/lang/String;)[B
        048b0d60: PrintStream.writeChars([CII)V
        048b0dc0: PrintStream.print(Ljava/lang/String;Z)V
        048b0e28: PrintStream.println(Ljava/lang/String;)V
        048b0e78: DiningPhilosophers$Philosopher.status(Ljava/lang/String;)V
        048b0ec0: DiningPhilosophers$Philosopher.run()V
        048b0f10: Thread.run()V
        048b0f48: RVMThread.run()V
        048b0f98: RVMThread.startoff()V
        048b0fd8: fffffffd

First GC cycle works but thread crashes shortly after.

        Confucius: Picking up fork 4
        Confucius: Picking up fork 0  [POLL] rc: Triggering collection
        notifying  4
          [POLL] rc: Triggering collection
        GC already triggered
        [STWController: Request recieved.] 1
        [STWController: Stopping the world...]
        [STWController: Triggering worker threads...]
        Collection 1:        reserved = 16 MB (4096 pgs)      used = 16 MB (4096 pgs)      total = 16 MB (4096 pgs)
          Before Collection: used = 16.00 Mb = boot 0.00 Mb + immortal 0.00 Mb + meta 0.00 Mb + los 0.00 Mb + sanity 0.00 Mb + non-moving 0.00 Mb + sm-code 0.00 Mbb
                             used = 4096 pgs = boot 0 pgs + immortal 0 pgs + meta 2 pgs + los 0 pgs + sanity 0 pgs + non-moving 0 pgs + sm-code 0 pgs + lg-code 0 ps
        Key: (I)mmortal (N)onmoving (D)iscontiguous (E)xtent (F)raction
             HEAP_START 0x0000000000000000
        AVAILABLE_START 0x0000000004400000
               boot IN  0x0000000000000000->0x00000000043fffff E 0x0000000004400000
           immortal IND []
               meta  ND [0x0000000004c00000->0x0000000004ffffff]
                los  ND []
             sanity  ND []
         non-moving  ND []
            sm-code  ND []
            lg-code  ND []
                ss0   D []
                ss1   D []
              trace  ND []
                 rc  ND [0x0000000005800000->0x0000000005bfffff, 0x0000000005400000->0x00000000057fffff, 0x0000000005000000->0x00000000053fffff, 0x0000000004400000]
              rclos  ND [0x0000000004800000->0x0000000004bfffff]
              gcspy IND []
          AVAILABLE_END 0x00000000f0000000
               HEAP_END 0x00000000f0000000
        computeThreadRoots start
        thread slot: 5/0
        scanning  5
        scanning fp 0x486eab0 ip 0x34a2c24
        start scan: 0x450d058/ 5/0x34a2c24/0x486eb08/0x486eab0/0x44da4f0
        Scanning thread  5 from thread  3
        Thread  5 at fp = 0x486eb08 0x32b3a90
        Thread  5 at fp = 0x486eb90 0x311cca9
        Thread  5 at fp = 0x486ebf8 0x3040528
        Thread  5 at fp = 0x486ec68 0x3040603
        Thread  5 at fp = 0x486ecb8 0x32eaf76
        Thread  5 at fp = 0x486ed00 0x33991b6
        Thread  5 at fp = 0x486ed40 0x343d0a2
        Thread  5 at fp = 0x486ed70 0x33aa240
        Thread  5 at fp = 0x486ee58 0x33aa777
        Thread  5 at fp = 0x486eec8 0x311f298
        Thread  5 at fp = 0x486ef48 0x33d4f00
        Thread  5 at fp = 0x486ef98 0x34a3771
        thread slot: 2/1
        scanning  2
        scanning fp 0x4813f98 ip 0x34a374a
        start scan: 0x44dd298/ 2/0x34a374a/0x4813fd8/0x4813f98/0x44da130
        Scanning thread  2 from thread  3
        thread slot: 3/2
        thread slot: 4/3
        thread slot: 1/4
        scanning  1
        scanning fp 0x488fd78 ip 0x34a5bc2
        start scan: 0x451c058/ 1/0x34a5bc2/0x488fdd0/0x488fd78/0x45250e0
        Scanning thread  1 from thread  3
        Thread  1 at fp = 0x488fdd0 0x34a721f
        Thread  1 at fp = 0x488fe50 0x3407f27
        Thread  1 at fp = 0x488fe90 0x34a8b93
        Thread  1 at fp = 0x488fec8 0x32eaa1b
        Thread  1 at fp = 0x488ff10 0x303f3a7
        Thread  1 at fp = 0x488ff48 0x33d4f00
        Thread  1 at fp = 0x488ff98 0x34a3771
        thread slot: 6/5
        scanning  6
        scanning fp 0x48b0d60 ip 0x3407f27
        start scan: 0x451c4d8/ 6/0x3407f27/0x48b0da0/0x48b0d60/0x4525220
        Scanning thread  6 from thread  3
        Thread  6 at fp = 0x48b0da0 0x34a8b93
        Thread  6 at fp = 0x48b0dd8 0x30e34f2
        Thread  6 at fp = 0x48b0e28 0x30e2982
        Thread  6 at fp = 0x48b0e78 0x32ead80
        Thread  6 at fp = 0x48b0ec0 0x32eab3c
        Thread  6 at fp = 0x48b0f10 0x303f3a7
        Thread  6 at fp = 0x48b0f48 0x33d4f00
        Thread  6 at fp = 0x48b0f98 0x34a3771
        thread slot: 7/6
        scanning  7
        scanning fp 0x48d1d60 ip 0x3407f27
        start scan: 0x451c958/ 7/0x3407f27/0x48d1da0/0x48d1d60/0x4525360
        Scanning thread  7 from thread  3
        Thread  7 at fp = 0x48d1da0 0x34a8b93
        Thread  7 at fp = 0x48d1dd8 0x30e34f2
        Thread  7 at fp = 0x48d1e28 0x30e2982
        Thread  7 at fp = 0x48d1e78 0x32ead80
        Thread  7 at fp = 0x48d1ec0 0x32ea9c2
        Thread  7 at fp = 0x48d1f10 0x303f3a7
        Thread  7 at fp = 0x48d1f48 0x33d4f00
        Thread  7 at fp = 0x48d1f98 0x34a3771
        thread slot: 8/7
        scanning  8
        scanning fp 0x48f2740 ip 0x32c4b27
        start scan: 0x451cdd8/ 8/0x32c4b27/0x48f2778/0x48f2740/0x45254a0
        Scanning thread  8 from thread  3
        Thread  8 at fp = 0x48f2778 0x327f3f6
        Thread  8 at fp = 0x48f27d8 0x340cd1f
        Thread  8 at fp = 0x48f2830 0x329e06a
        Thread  8 at fp = 0x48f28c0 0x329e53c
        Thread  8 at fp = 0x48f2928 0x32acfa4
        Thread  8 at fp = 0x48f29a0 0x32a2d3b
        Thread  8 at fp = 0x48f2a30 0x32af362
        Thread  8 at fp = 0x48f2a98 0x32acbd2
        Thread  8 at fp = 0x48f2b18 0x32b2378
        Thread  8 at fp = 0x48f2b90 0x3497f3a
        Thread  8 at fp = 0x48f2c20 0x349829e
        Thread  8 at fp = 0x48f2cc0 0x34aecec
        Thread  8 at fp = 0x48f2d58 0x3405f28
        Thread  8 at fp = 0x48f2de8 0x3465e18
        Thread  8 at fp = 0x48f2e28 0x305b680
        Thread  8 at fp = 0x48f2e70 0x305d24c
        Thread  8 at fp = 0x48f2eb8 0x32eaa8d
        Thread  8 at fp = 0x48f2f10 0x303f3a7
        Thread  8 at fp = 0x48f2f48 0x33d4f00
        Thread  8 at fp = 0x48f2f98 0x34a3771
        thread slot: 9/8
        scanning  9
        scanning fp 0x4913578 ip 0x32c4b27
        start scan: 0x452a298/ 9/0x32c4b27/0x49135b0/0x4913578/0x45255e0
        Scanning thread  9 from thread  3
        Thread  9 at fp = 0x49135b0 0x327f3f6
        Thread  9 at fp = 0x4913610 0x340cd1f
        Thread  9 at fp = 0x4913668 0x329e06a
        Thread  9 at fp = 0x49136f8 0x329e53c
        Thread  9 at fp = 0x4913760 0x32acfa4
        Thread  9 at fp = 0x49137d8 0x32a2d3b
        Thread  9 at fp = 0x4913868 0x32af362
        Thread  9 at fp = 0x49138d0 0x32acbd2
        Thread  9 at fp = 0x4913950 0x32b2378
        Thread  9 at fp = 0x49139c8 0x3497f3a
        Thread  9 at fp = 0x4913a58 0x349829e
        Thread  9 at fp = 0x4913af8 0x34aecec
        Thread  9 at fp = 0x4913b90 0x345fce1
        Thread  9 at fp = 0x4913c08 0x345fc72
        Thread  9 at fp = 0x4913c50 0x309835e
        Thread  9 at fp = 0x4913cb8 0x302ca9e
        Thread  9 at fp = 0x4913d18 0x302cca6
        Thread  9 at fp = 0x4913d60 0x30e32fb
        Thread  9 at fp = 0x4913dc0 0x30e3574
        Thread  9 at fp = 0x4913e28 0x30e2982
        Thread  9 at fp = 0x4913e78 0x32ead80
        Thread  9 at fp = 0x4913ec0 0x32eaac1
        Thread  9 at fp = 0x4913f10 0x303f3a7
        Thread  9 at fp = 0x4913f48 0x33d4f00
        Thread  9 at fp = 0x4913f98 0x34a3771
        thread slot: 0/9
        computeThreadRoots finished
        scanBootImage start
        cursor: 0x0000000004000000 Image: 0x0000000000108000 Map Start: 0x0000000004000000 end: 0x000000000404d98c
        Thread  3: scanBootImage finished
        <boot image roots: 110 refs: 843850>    Processing GC in parallel
        Thread  3:     processing delayed root objects
        Thread  3:     processing gray objects
        Thread  3:     finished processing gray objects
        Thread  3:     finish completeTrace
           After Collection: used = 3.03 Mb = boot 0.00 Mb + immortal 0.00 Mb + meta 0.00 Mb + los 0.00 Mb + sanity 0.00 Mb + non-moving 0.00 Mb + sm-code 0.00 Mb M
                             used = 778 pgs = boot 0 pgs + immortal 0 pgs + meta 1 pgs + los 0 pgs + sanity 0 pgs + non-moving 0 pgs + sm-code 0 pgs + lg-code 0 pgs
        Key: (I)mmortal (N)onmoving (D)iscontiguous (E)xtent (F)raction
             HEAP_START 0x0000000000000000
        AVAILABLE_START 0x0000000004400000
               boot IN  0x0000000000000000->0x00000000043fffff E 0x0000000004400000
           immortal IND []
               meta  ND [0x0000000004c00000->0x0000000004ffffff]
                los  ND []
             sanity  ND []
         non-moving  ND []
            sm-code  ND []
            lg-code  ND []
                ss0   D []
                ss1   D []
              trace  ND []
                 rc  ND [0x0000000005800000->0x0000000005bfffff, 0x0000000005000000->0x00000000053fffff, 0x0000000004400000->0x00000000047fffff]
              rclos  ND [0x0000000004800000->0x0000000004bfffff]
              gcspy IND []
          AVAILABLE_END 0x00000000f0000000
               HEAP_END 0x00000000f0000000
                             reserved = 3 MB (778 pgs)      used = 3 MB (778 pgs)      total = 16 MB (4096 pgs)
            Collection time: 916.46 ms
        [STWController: Worker threads complete!]
        [STWController: Resuming mutators...]
        [STWController: Waiting for request...]
        waiting  4

        Confucius: Eating...
        Confucius: Picking up fork 4
        Confucius: Picking up fork 0
        Confucius: Eating...
        Confucius: Picking up fork 4
        Confucius: Picking up fork 0
        Confucius: Eating...
        Confucius: Picking up fork 4
        Confucius: Picking up fork 0
        Confucius: Eating...
        Confucius: Picking up fork 4
        Confucius: Picking up fork 0
        Confucius: Eating...
        Confucius: Picking up fork 4
        Socrates: Picking up fork 4
        Plato: Eating...QEMU 5.0.0 monitor - type 'help' for more information
        (qemu) stop
        (qemu) info registers
        RAX=0000000004473bd8 RBX=0000000000000000 RCX=0000000004473be0 RDX=0000000004473bd8
        RSI=000000000451c4d8 RDI=0000000000000000 RBP=0000000000000000 RSP=00000000048b0ba0
        R8 =0000000000000000 R9 =0000000000000000 R10=0000000000000000 R11=0000000000000000
        R12=0000000000000000 R13=0000000000000000 R14=0000000000000000 R15=0000000000000000
        RIP=00000000033fcdc9 RFL=00000003 [------C] CPL=0 II=0 A20=1 SMM=0 HLT=1
        ES =0000 0000000000000000 00000000 00000000
        CS =0008 0000000000000000 0fffffff 00a09a00 DPL=0 CS64 [-R-]
        SS =0000 0000000000000000 ffffffff 00c09300 DPL=0 DS   [-WA]
        DS =0000 0000000000000000 00000000 00000000
        FS =0000 0000000000000000 00000000 00000000
        GS =0000 0000000000000000 00000000 00000000
        LDT=0000 0000000000000000 0000ffff 00008200 DPL=0 LDT
        TR =0000 0000000000000000 0000ffff 00008b00 DPL=0 TSS64-busy
        GDT=     0000000000100810 00000017
        IDT=     0000000000001000 000005ff
        CR0=80000011 CR2=0000000000000000 CR3=0000000000101000 CR4=000006a0
        DR0=0000000000000000 DR1=0000000000000000 DR2=0000000000000000 DR3=0000000000000000
        DR6=00000000ffff0ff0 DR7=0000000000000400
        EFER=0000000000000500
        FCW=0000 FSW=0000 [ST=0] FTW=00 MXCSR=00000000
        FPR0=0000000000000000 0000 FPR1=0000000000000000 0000
        FPR2=0000000000000000 0000 FPR3=0000000000000000 0000
        FPR4=0000000000000000 0000 FPR5=0000000000000000 0000
        FPR6=0000000000000000 0000 FPR7=0000000000000000 0000
        XMM00=0000000000000000000000004f000000 XMM01=0000000000000000000000003f800000
        XMM02=00000000000000000000000000000000 XMM03=00000000000000000000000000000000
        XMM04=00000000000000000000000000000000 XMM05=00000000000000000000000000000000
        XMM06=00000000000000000000000000000000 XMM07=00000000000000000000000000000000
        XMM08=00000000000000000000000000000000 XMM09=00000000000000000000000000000000
        XMM10=00000000000000000000000000000000 XMM11=00000000000000000000000000000000
        XMM12=00000000000000000000000000000000 XMM13=00000000000000000000000000000000
        XMM14=00000000000000000000000000000000 XMM15=00000000000000000000000000000000

Creating a new class Trace to create a trace events in hope of finding the cause. I have been debugging this issue for the past week.