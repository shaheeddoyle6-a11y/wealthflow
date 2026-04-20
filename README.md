import { useState, useEffect } from "react";
import { base44 } from "@/api/base44Client";
import { useAuth } from "@/lib/AuthContext";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/select";
import { motion } from "framer-motion";
import { CheckCircle2, User } from "lucide-react";

const INCOME_RANGES = ["Under $2,000", "$2,000–$4,000", "$4,000–$6,000", "$6,000–$10,000", "$10,000+"];
const ALL_GOALS = ["Pay off debt", "Build emergency fund", "Open TFSA", "Open RRSP", "Open FHSA", "Start investing", "Buy a home", "Retirement planning"];

export default function Profile() {
  const { currentUser } = useAuth();
  const [form, setForm] = useState({ job_title: "", monthly_income: "", goals: [], bio: "" });
  const [saving, setSaving] = useState(false);
  const [saved, setSaved] = useState(false);

  useEffect(() => {
    if (currentUser) {
      setForm({
        job_title: currentUser.job_title || "",
        monthly_income: currentUser.monthly_income || "",
        goals: currentUser.goals || [],
        bio: currentUser.bio || "",
      });
    }
  }, [currentUser]);

  async function handleSave(e) {
    e.preventDefault();
    setSaving(true);
    await base44.auth.updateMe(form);
    setSaving(false);
    setSaved(true);
    setTimeout(() => setSaved(false), 2500);
  }

  function toggleGoal(goal) {
    setForm(f => ({
      ...f,
      goals: f.goals.includes(goal) ? f.goals.filter(g => g !== goal) : [...f.goals, goal],
    }));
  }

  return (
    <div className="max-w-xl">
      <motion.div initial={{ opacity: 0, y: -10 }} animate={{ opacity: 1, y: 0 }} className="mb-8">
        <h1 className="text-2xl font-display font-semibold">My Profile</h1>
        <p className="text-sm text-muted-foreground mt-1">Your personal info and financial goals.</p>
      </motion.div>

      {/* Identity card */}
      <motion.div initial={{ opacity: 0, y: 20 }} animate={{ opacity: 1, y: 0 }} transition={{ delay: 0.1 }}
        className="bg-card rounded-xl border border-border p-6 mb-6 flex items-center gap-4">
        <div className="w-14 h-14 rounded-full bg-primary flex items-center justify-center shrink-0">
          <span className="text-primary-foreground text-xl font-semibold">
            {currentUser?.full_name?.[0] || "?"}
          </span>
        </div>
        <div>
          <p className="font-semibold text-foreground">{currentUser?.full_name}</p>
          <p className="text-sm text-muted-foreground">{currentUser?.email}</p>
          <p className="text-xs text-muted-foreground mt-0.5">ID: {currentUser?.id?.slice(0, 8).toUpperCase()}</p>
        </div>
      </motion.div>

      <motion.form initial={{ opacity: 0, y: 20 }} animate={{ opacity: 1, y: 0 }} transition={{ delay: 0.2 }}
        onSubmit={handleSave} className="bg-card rounded-xl border border-border p-6 space-y-5">
        <div className="space-y-1.5">
          <Label className="text-xs text-muted-foreground">Job Title</Label>
          <Input placeholder="e.g. Software Developer" value={form.job_title}
            onChange={e => setForm({ ...form, job_title: e.target.value })} className="bg-background" />
        </div>

        <div className="space-y-1.5">
          <Label className="text-xs text-muted-foreground">Monthly Income Range</Label>
          <Select value={form.monthly_income} onValueChange={v => setForm({ ...form, monthly_income: v })}>
            <SelectTrigger className="bg-background"><SelectValue placeholder="Select range" /></SelectTrigger>
            <SelectContent>
              {INCOME_RANGES.map(r => <SelectItem key={r} value={r}>{r}</SelectItem>)}
            </SelectContent>
          </Select>
        </div>

        <div className="space-y-2">
          <Label className="text-xs text-muted-foreground">Financial Goals</Label>
          <div className="flex flex-wrap gap-2">
            {ALL_GOALS.map(goal => (
              <button key={goal} type="button" onClick={() => toggleGoal(goal)}
                className={`text-xs px-3 py-1.5 rounded-full border transition-all ${
                  form.goals.includes(goal)
                    ? "bg-primary text-primary-foreground border-primary"
                    : "bg-background border-border text-muted-foreground hover:border-primary"
                }`}>
                {goal}
              </button>
            ))}
          </div>
        </div>

        <div className="space-y-1.5">
          <Label className="text-xs text-muted-foreground">About Me (optional)</Label>
          <Input placeholder="A short note about your financial situation" value={form.bio}
            onChange={e => setForm({ ...form, bio: e.target.value })} className="bg-background" />
        </div>

        <Button type="submit" disabled={saving} className="w-full">
          {saved ? <><CheckCircle2 className="w-4 h-4 mr-2" /> Saved!</> : saving ? "Saving..." : "Save Profile"}
        </Button>
      </motion.form>
    </div>
  );
}
