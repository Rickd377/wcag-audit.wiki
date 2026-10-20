<img width="652" height="1128" alt="image" src="https://github.com/user-attachments/assets/6596e139-f42a-4318-ad6e-7afacf1ce9fb" />

<a href="https://muzieklesinamersfoort.nl/">website</a>

1. Background and foreground colors do not have a sufficient contrast ratio.
Oplossing: geen witte tekst gebruiken op een gele achtergrond.

2. Links do not have a discernible name
Oplossing: Een aria-label geven aan elementen zoals logos of buttons die geen duidelijke beschrijving hebben wat het doet bijvoorbeeld een dropdown menu.

3. Touch targets do not have sufficient size or spacing.
Oplossing voeg wat padding toe zodat op mobile je niet een ini mini knopje hoeft te klikken.

4. Document does not have a main landmark.
Oplossing: De website gebruikt fade-in animaties om elementen in te laden als je scrolt. het houdt dus geen rekening mee met screenreaders.

5. All heading elements contain content.
Oplossing: Er is een lege h3 tag in de website.

6. Identical links have the same purpose.
Oplossing: Er zijn meerdere elementen die hetzelfde lijken te doen maar is niet aangegeven met een aria-label.

7. Heading elements are not in a sequentially-descending order
Oplossing: gebruikt header elementen alleen voor de font size en word niet op de juiste manier gebruikt door ze de juiste voororde te geven.