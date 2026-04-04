<img width="780" height="500" alt="image" src="https://github.com/user-attachments/assets/a775f407-e53e-4b0e-b2fa-7e1173fb67ea" />

## Understanding the Problem First

<img width="550" height="500" alt="image" src="https://github.com/user-attachments/assets/b406f35e-4363-4cc3-b31a-b178875b2a6b" />

<html>
<body>
<!--StartFragment--><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">The key insight is that sensors work like a <strong>liquid column</strong>: if B1=1 (above liquid), then B2 and B3 must also be 1. Any other combination is physically impossible → error.</p>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Variable declarations</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">First, here's exactly what to declare in CODESYS under <strong>Global Variables</strong>:</p>
<div class="overflow-x-auto w-full px-2 mb-6">
Name | Type | Role
-- | -- | --
B1 | BOOL | Input – Tank empty sensor
B2 | BOOL | Input – Minimum fill sensor
B3 | BOOL | Input – Overflow sensor
H1 | BOOL | Output – Fill level correct
H2 | BOOL | Output – Fill level too low
H3 | BOOL | Output – Fill level too high
H4 | BOOL | Output – Tank empty
H5 | BOOL | Output – Sensor error

</div><!--EndFragment-->
</body>
</html>
