# 1/21/2022 - Number Systems

### [Number Systems — Decimal, Binary, Octal and Hexadecimal](https://medium.com/coderscorner/number-systems-decimal-binary-octal-and-hexadecimal-5e567e55ab28)
Bases are numbers used in systems containing a set amount or combination of different digits and letters. All of these systems are able to represent any other number, even those outside their digits. There are a variety of these systems, including decimal which uses 10 digits, binary which only uses 2, and hexadecimal which uses 10 digits and 6 characters.  Each system has its own rules that allow the represented number to be understood. In the binary system, there are only two digits to work with so their placement is how meaning is determined. Each position is 2 raised to the power of that position, so 110 would be the equivalent of 1(2^2) + 1(2^1) + 0(2^0) = 6.  I found the binary system hard to grasp but after consulting other sources I have a better understanding of its basics. 

Without much foreknowledge of the binary system, this article, though written in simple language, was a bit difficult to understand. I do not have the best mind for numbers or computers, but I enjoy a change in what I'm used to. Understanding the basics is certainly necessary for advancing forward and I do feel that I now have an improved idea of how the binary system functions. I think this article might be good for people who have a better natural sense of numbers systems. For people with my understanding of technology, it may not be the best, but I highly doubt a large portion of the people in this class would fit into this category. Not everything needs to be perfectly understood immediately, sometimes some work is necessary and that is simply a part of learning new things. 

***
### [Hexadecimal Notation](https://medium.com/coderscorner/hexadecimal-notation-c696eb32328a)
The _hexadecimal_ system uses 9 digits (0-9) and 6 characters (A-F). These numbers are preceded by 0x to indicate that it is a hexadecimal number. The letters can be uppercase or lowercase without changing the meaning. After the first 9 digits are used, the 6 symbols are then used (e.g. 1=1, 11=B). A _bit_ is a 1 or 0 in the binary system. To translate from binary to hexadecimal, the binary is split into 4-bit groupings which are then converted to hexadecimal. When the number of bits is not divisible by 4, it is padded with zeros. Each hexadecimal symbol can be converted into 4 binary digits. 

The section focusing on converting hexadecimal to binary was lacking in detail. There is no real rule shown for translation, instead just showing examples of translated digits. The article is fairly strong aside from this and needed less outside research than the previous article for me to understand it at a basic level. My initial reaction was still confusion, so I went back to the binary system and examined it more until hexadecimal made more sense. It is clear that an understanding of binary is a necessity to understand hexadecimal, as the conversions to and from the two systems are frequently seen. 


***
### [Signed and Unsigned Numbers](https://medium.com/coderscorner/signed-and-unsigned-numbers-c8cdc54bff87)

In the world of computers, _word_ is a unit of data that's bit length is defined, allowing a CPU (central processing unit) to process it in one action. In a binary word, the left most digit is called the _most significant bit_ while the opposite digit on the right side is known as the _least significant bit_. Machines often use 64-bit words, though prior to recent years 32-bit words were the most common. Since both positive and negative numbers are used in computer programs, a method to differentiate between the two exists; these are called signed numbers. _Signed numbers_ can be positive or negative, and are marked to indicate which they are. _Unsigned numbers_ can only be positive. When determining if a signed number is positive or negative, one simply looks at the _sign bit_, which is in the left spot (the most significant bit). If this sign bit is a 0, it is a positive number. If it is a 1, it is negative. _Zero extension_ is the process of converting unsigned or positive numbers with w-bits (w is a constant but beyond that - ???) to 32 or 64-bit numbers. To do this, zeros are added to the left until the digits reach the desired quantity. _Sign extension_ is another form of transitioning numbers to the necessary size, in this case converting a negative value using fewer bits into a greater number of bits, all while keeping the same value. To begin, two's complement is found by inverting all ones and zeros and then adding one on the right. The sign bit (1) is then extended to reach the proper bit count. 

I still don't fully understand the concept of w-bits, aside from them being a kind of constant. I understand they have something to do with a computer's capacity but the research I did left me unsure. To get a better grasp of unsigned and signed numbers in general, I referenced two outside videos: [Sign Extension](https://youtu.be/Tu91Z0o5M7g) and [Basics of Signed and Unsigned Numbers](https://youtu.be/miwMEUfkqfY). These helped to broaden my understanding outside of the given reading with a different manner of presenting the information. I find that the author of this article assumes more knowledge than I have in this area.


***
### [Binary Numbers and Base Systems as Fast as Possible](https://youtu.be/LpuPe81bc2w)

In the base ten or decimal system, there are 10 symbols (0-9) available to convey meaning. After these are used, _positional notation_ is used to indicate meaning - this is done by adding digits. In the binary system, there are only 2 symbols so each new digit added has a value two times that of the digit to its right. These values are multiplied by the ones in their respective position. Base systems with more than 10 digits often use letters to increase the number of symbols (e.g. the hexadecimal system). When this is done, it is considered an _alphanumeric_ system. This is used to create URL shorteners, where large numbers representing data are compressed. Using digits 0-9 and the entire alphabet in upper and lowercase creates a base 62 system, allowing for the representation of up to 14 million with just 4 digits. 

This video was very clear and easy to understand so I would recommend it to someone trying to understand binary and base systems. Watching this, I felt like it suddenly made much more sense than the article on the same topic. I believe that this is due to the speaker not assuming I had prior knowledge. Additionally, I had already read the first article and had a basic level of understanding of the topic going in. These factors contributed to this being the best lesson out of the 4 assigned readings. 

***
# 1/28/2022 - [Chapter 3: On the Motherboard](https://learning-oreilly-com.cobalt.champlain.edu/library/view/complete-comptia-a/9780134393193/ch03.html#ch03lev1sec2)

**Processor Overview and Basics**

There is a _processor_ (also known as a _CPU_ or _microprocessor_) in every computer. This specialized chip determines what the computer is capable of. Processors are responsible for a variety of tasks including calculating, executing instructions, and responding to input commands to produce output.  The speed of a processor, which varies from processor to processor, is measured in a unit known as _gigahertz_ (GHz). 1 gigahertz is equal to 1 billion cycles per second. The 1's and 0's processors operate on move from piece to piece on electric lines known as _buses_. The buses inside the CPU are called the _internal data bus_. When communicating with outside devices, the data travels along the _external data bus_. Larger buses have speedier performance time. The calculations and comparisons done in the processor are done by the _arithmetic logic unit (ALU)_. 
[Bus Performance](https://learning-oreilly-com.cobalt.champlain.edu/api/v2/epubs/urn:orm:book:9780134393193/files/graphics/03fig04.jpg)

**Cache, Clocking, and Graphics Processing Unit (GPU)**

One type of memory is _cache memory_, which is very fast to increase the speed the processor operates at. After cache, the second fastest storage is RAM and then the hard drive, each taking more time for the processor to pull data from. A _clock_ signal is generated by the motherboard to control the transfer of binary data in and out of the CPU. During each clock cycle (represented by a sine wave), data is sent 4 times. For improved graphics, a GPU is used. This creates better video performance. Sometimes these are contained within the CPU. These integrated GPUs can either share memory with the rest of the system or have their own memory block. 

**Processor Cooling and Chipsets**

Overheating can damage a processor so it is a necessity to keep them cool. Several major producers of CPUs have technologies that reduce the CPU's energy consumption by slowing down or turning off parts of the processor when overheating sets in.  In addition to this, _heat sinks_ and fans aid in keeping the CPU cool. A heat sink is a piece of metal that absorbs heat from the processor which is then blown away by the airflow in the computer case. 
The most important chips on the motherboard are those working with the processor in close proximity. These are known as the _chipset_.  

This section of the textbook is well explained and easy to understand. The use of analogies, such as fast-food workers, as well as diagrams, makes the concept of processors, memory drives, cooling, chipsets, and what they do clear on a basic level. I was not confused by the majority of these topics. Understanding how each piece of the motherboard functions is important foundational knowledge to continue to build on. Without this, the inner workings of the computer would be murky and confusing, which is a poor base for understanding how systems operate. 

# 02/05/2022 - Chapter 6: Memory 

**Memory Overview**

The two main types of computer memory are RAM and ROM. _RAM_ stands for random-access memory and _ROM_ stands for read-only memory. The two main categories of RAM are dynamic RAM and static RAM. DRAM is less expensive but not as fast as SRAM, as the 1s and 0s inside DRAM must be refreshed, slowing it down. During this refresh process, the 1s and 0s are rewritten to the memory chip. Both SRAM and DRAM can be found on the motherboard, with a small amount of SRAM present inside the processor and select other locations. Most DRAM is on the actual motherboard. Another name for SRAM is cache memory. It holds data that needs to be accessed often so that it is readily available. 

**Planning A Memory Installation: Memory Module Types and Memory Features**

Many determinations of what a motherboard requires can be found in the documentation of the system. This includes supported features and necessary memory (both quantity and type). There are a variety of memory module types that all vary in function. _Synchronous DRAM_ performs quick burst memory access, synchronizing itself with the CPU clock signal to increase the speed of memory access. _Double data rate_ (DDR) memory is twice as fast as older SDRAM as it sends data on both the rise and fall of the clock signal. DDR2 and DDR3 are improvements on DDR. None are compatible with each other. DDR3 has more efficient power utilization. There is a lower voltage version of DDR3, known as DDR3L. DDR4 is a lower voltage option that's faster than DDR3 models. 

The chipset determines whether or not a motherboard can support faster memory chips. The design of the chipset and motherboard are crucial in determining what type of memory chip is supported. _Parity_ is a method to check the accuracy of data. Systems that use parity check accuracy by having a designed parity bit that is a 0 when an even number of bits are 1 and becomes 1 when an odd number of bits are 1. This shows if one bit is incorrect. Systems may also use ECC (error correcting code) as a higher-end alternative. The type needed will vary based on the motherboard. 

Unbuffered memory is used in low to medium-powered computers and is faster than buffered or registered memory. Buffered memory is more accurate than unbuffered as it delays all data transfers by one clock tick to check for accuracy. 

**Windows Disk Caching**

_Virtual memory_ is a way to use hard drive space as if it were RAM. This allows for the running of large applications as well as running many applications simultaneously. Hard drive space adjusts to the needs of the system. _Swap files_ are blocks of hard drive space that can be used like RAM by applications. 
> ["To adjust the virtual memory size, perform the following: In Windows 10, access the Start button > Settings > in the Find a setting search textbox, type "performance" > select the Adjust the appearance and performance of Windows link > Advanced tab > Change button. Change the parameters and click the OK button twice."](https://learning-oreilly-com.cobalt.champlain.edu/library/view/complete-comptia-a/9780134393193/ch06.html#ch06lev1sec7)

**Monitoring Memory Usage In Windows**

In the Windows Task Manager, the Performance tab can be selected to view graphs of the CPU and memory usage. _Total physical memory_ is the amount of RAM installed. The _cached physical memory_ is the number of memory pages that could be added if needed. _Handles_ are the number of resources the system is using. _Threads_ are the number of objects currently executing program instructions inside running processes. _Processes_ are any active executable program. Memory composition is broken down into sections: in use, modified, standby, and free. 

**Flash Memory**

As a non-volatile, solid-state memory, flash memory can hold data even when the computer is off. It can be found in Pcs, smartphones, tablets, and more. USB flash drives can store up to 256GB of data with current technology. 

**Reflection**

This chapter was very definition-heavy, focusing on many categories and types of memory storage and other pieces of motherboards. It was not an overly complicated chapter, however, I found the method of charts that frame all information as equally important an overwhelming way to take in new information. I think this entry in the reading journal suffers because of it as I have a poor understanding of what is necessary information and what is more inconsequential. It left me a bit muddled in the end. If I needed to reference this, I would likely have to refer back to my notes. 

# 2/21/2022 - Chapter 12: Computer Design and Troubleshooting Review

**Computer System Design** 

The main use someone needs a computer for will vastly impact the best design for them. CAD (computer-aided design) or CAM (computer-aided manufacturing) is one way computers are used in engineering. The needs of one of these systems varies dramatically from a gaming computer, an audio/video editing workstation, or a virtualization workstation. They are as different in construction as they are in function. It's important not to waste energy, money, and space on a computer with more than is needed. 

**Motherboard and Associated Component Design**

A motherboard is the basis for every system, housing all the other components. Due to this, ensuring compatibility is crucial in a functioning computer. Some technicians choose a chipset then motherboard, but what matters most is that they are both compatible and capable of supporting desired features. The two companies producing processors are Intel and AMD. From here, one must decide what processor cores and model they want. Other parts that need to be carefully considered are CPU size, motherboard socket size, cooling, and RAM.

**Power Supply and Case Design**

The most critical things to consider when deciding on power supply is size, total wattage (for voltage levels), number of connectors, and power efficiency. The power supply needs to, at a minimum, be able to power the entire system. Practcially, one must consider the space and connectors required for the amount of cables required, how loud it will be, and voltage protection. The case, power supply, and motherboard must all share the same form factor. Important features in the case include size, cable management, fan number and placement, and ease of cover removal. Air filters can be installed at the intake to prevent dust and dirt from entering the system. 

**Storage Subsystem Design**

The customers needs determine what storage will be required. The amount of data, how long it will be stored, and how long the system will be in use are all factors in the design. Internal/external power, drive buffers, device speed, and more are all brought into consideration. 

**Audio/DisplaySubsystem Design**

Both audio and display design are entirely dependent on customer need and are quite simple. In audio design, speaker amount, size, and quality are decided, which should all be left to the customer to decide. The use of the system will help in deciding what display is needed. Important things to consider are amount and type of display, size/aspect ratio, contrast ratio, and video adapter. 

**Mobility Design**

This section focuses on mobile devices such as laptops. It looks at the different components included in these devices in comparison to those on a desktop. 

**Troubleshooting Overview**
The 6 steps to troubleshooting are as follows: 
1. Identify the issue: To do this, ask the client to re-create or demonstrate the issue. This will often show if the issue is the users error or if there is an actual issue as well as confirming they are using the proper term. Verify anything that seems obvious, such as making sure everything is connected. 

2. Establish a theory of probable cause: Establishing a theory based on step one will help you plan for a solution. The boot process is the process of restarting a computer so that its power on self-test (POST) can find the issue. In this process, the following steps are taken: The power supply sends a signal confirming good power. The CPU checks BIOS for software. The CPU then executes POST. System resources are retrieved and assigned to various ports, devices, and adapters. Video is initialized and the cursor appears. POST continues checking hardware and error messages are able to appear. The system finally checks for an operating system to load. 

3. Test the theory to determine the cause
4. Establish a plan to solve the problem and put the solution into action
5. Verify the entire system functions and if needed implement needed preventative measures
6. Document findings, actions, and outcomes








