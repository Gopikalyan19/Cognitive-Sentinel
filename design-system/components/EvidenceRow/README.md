# EvidenceRow

An evidence row shows one claim, where it came from and how much it counts.

**Anatomy:** a side dot (`up-500` supports the AI's answer, `warn-500` argues against settling, `neutral` open or missing), the evidence ID tag, the source in `body` 500, the time in `id` style at the right; the claim in `body`; then hypothesis tags and a quality tag.

**Responsive:** from 1280px the rows sit in a six-column table (ID, Source, Time, Claim, Supports, Quality); below that they stack as shown. Filter tabs above the list (All, For, Against, Open) wrap rather than scroll.

Source: `Evidence` in `src/ui/screens.tsx`.
