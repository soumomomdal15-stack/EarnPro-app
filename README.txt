EarnPro landing page (static, deploy on Vercel)

1. vercel.com -> Add New -> Project -> upload this folder (or push it to GitHub and import it). No build step, framework "Other".
2. Open https://<your-project>.vercel.app/?ref=EPABC123 - the code shows with a Copy button and the Download button.
3. Admin Panel -> App / APK Manager: paste the APK link, version and your Vercel address, then Publish.
   The page reads the APK link live from Firestore, so no redeploy is needed when you publish a new APK.
4. Publish the firestore rule for settings/appRelease from firestore.rules.snippet (public read for that one document).
