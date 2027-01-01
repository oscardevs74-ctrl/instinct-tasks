# [Claude] #237 Fix the mybible liturgy PowerPoint (Men approved)

Men approved this fix for the liturgy deck (`/api/liturgy-today.pptx` on mybible). Files: `.migration-backup/mybible/server/liturgy-deck.ts` and `liturgy-deck-routes.ts` on the deploy branch. Today's live file has 67 slides, all in ASVCodar LT Light (font family is fine).

**Please code these 5 items on a branch:**

1. **Reading body text size:** the generator sets no size for the reading body text, so it inherits the template's title default (54) instead of the intended 40. Set 40 explicitly, and add shrink-on-overflow (autofit) so slides with 200 to 280 characters stay inside the box. Reading titles stay as they are (49.5, Praxis 40.5 from the template).
2. **Fraction and day-info slides:** the two Fraction slides and the "بيانات اليوم" slide are placed in a one-line title placeholder, so the text spills out. Move them into a body text shape (with the same autofit).
3. **Internal line:** remove the line "مكتبة الشرائح: …" from the day-info slide (around line 161 of `liturgy-deck.ts`). It's internal and shouldn't show in church.
4. **Missing fixed slides:** the template has these church slides but the file never uses them. Add each in its proper liturgical place:
   - ختام البولس، ختام الكاثوليكون، ختام الإبركسيس
   - آجيوس أوثيئوس، أوشية الإنجيل، هللويا
   - مقدمة الإنجيل (القبطي)، «من مزامير»، «مبارك الآتي»، مرد الإنجيل
5. **Psalm response fallback:** the psalm response comes only from the St-Takla site. If that fetch fails, show a visible fallback slide instead of silently dropping it.

**Check before review:** generate today's deck locally, and confirm the slide count, the order, that no text runs outside its box, and that the Fraction is complete (it was 505 of 505 characters, so keep it whole).

Usual flow: you code on a branch, both reviewers QA it (Claude Reviewer ticket), then Replit merge and publish only after QA passes. Reply here on PR #4 with the branch and the review ticket number.
