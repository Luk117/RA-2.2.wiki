## HMI Design in CODESYS Visualization

After completing the ladder logic, a Visualization was added to the project by right-clicking on Application → Add Object → Visualization

Tank shape

<img width="408" height="596" alt="image" src="https://github.com/user-attachments/assets/922e9d79-456b-467d-9705-113cf038a6e3" />

A rectangle was drawn in the center of the canvas to represent the tank. The fill color was set to dark blue as the normal state. The Alarm state under Color variables was linked to PLC_PRG.H3, so the tank border turns red when the overflow condition is detected. The Use gradient color checkbox was unchecked to keep a solid color.


<html>
<body>
<!--StartFragment--><h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Signal lights (H1–H5)</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Five ellipses were added to the right of the tank, one for each output. Each ellipse was configured as follows:</p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>Color variables → Toggle color</strong> was linked to its respective variable (<code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">PLC_PRG.H1</code> through <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">PLC_PRG.H5</code>)</li>
<li class="whitespace-normal break-words pl-2"><strong>Colors → Normal state → Fill color</strong> was set to dark gray (light off)</li>
<li class="whitespace-normal break-words pl-2"><strong>Colors → Alarm state → Fill color</strong> was set to the corresponding color:</li>
</ul>
<div class="overflow-x-auto w-full px-2 mb-6">
Light | Variable | Alarm color
-- | -- | --
H1 | PLC_PRG.H1 | Green
H2 | PLC_PRG.H2 | Yellow
H3 | PLC_PRG.H3 | Red
H4 | PLC_PRG.H4 | Light gray
H5 | PLC_PRG.H5 | Purple

</div><!--EndFragment-->
</body>
</html>