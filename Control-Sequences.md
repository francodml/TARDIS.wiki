Control Sequences are pretty much the Advanced Mode of good ol' Legacy, with the key difference of being easily extendable.
Really, calling them _Control_ Sequences is wrong because this uses the _parts_ system, but who the heck cares.

The idea behind them is to provide an easy to use framework for custom advanced modes.

## Getting Started

### Sequence File

A CSequence file looks a lot like an interior's parts table, but it has extra steps.
This file should be saved in the lua/tardis/interiors folder, alongside your interior file.

    local Seq = {
        ID = "sequence_example",
        ["starter-control-1"] = {
            Controls={
                "followup-control-1",
                "followup-2",
                "followup-3"
            },
            OnFinish = function(int, ply, step, part) end,
            OnFail = function(int, ply, step, part) end
        },
        ["starter-control-2"] = {
            Controls={
                "followup-control-4",
                "followup-5",
                "followup-6"
            },
            OnFinish = function(int, ply, step, part) end,
            OnFail = function(int, ply, step, part) end
        }
    }

    TARDIS:AddCSequence(Seq)

This is the definition of a simple CSequence.
The table keys are part IDs, like the ones in the interior file.

Using starter-control-1 will initiate the sequence. From there, you would use the followup-controls in the order they were defined on the table.

Once all the parts have been used in order, the OnFinish function is called.
OnFinish will be the end result if the sequence is done right
Otherwise, OnFail will be called. The example above shows the order of the args on both. 

When a CSequence is in progress, all the parts of that sequence will receive a variable which can be used to determine whether or not it is being used in a sequence.
This is so individual developers can determine when a part is being used in a sequence, and modify its behaviour accordingly. This allows them to pick ANY part in their TARDIS for use with CSequences, while preserving their individual functionality.

It's recommended however, not to mix sequence starter parts with individual functioning ones, as this will
simultaneously engage the TARDIS into a CSequence as well as do the individual part's use function.

### Interior File - the heart of _your_ TARDIS

In the Interior file, you will need to add `Interior.Sequences = "CSequence.ID"` to the table, like in the example below.

	local T={}
	T.Base=true
	T.Name="Base"
	T.ID="base"
	T.Interior={
		Model="models/drmatt/tardis/2012interior/interior.mdl",
		ExitDistance=600,
		Portal={
			pos=Vector(-1,-353.5,136),
			ang=Angle(0,90,0),
			width=60,
			height=91
		},
            Sequences="sequence_example",
		Fallback={
			pos=Vector(0,-330,95),
			ang=Angle(0,90,0)
		},
		Sounds={
			Teleport={}, -- uses exterior sounds if not specified
			Power={
				On="drmatt/tardis/power_on.wav",
				Off="drmatt/tardis/power_off.wav"
			},
			SeqOK = "drmatt/tardis/seq_ok.wav",
			SeqBad = "drmatt/tardis/seq_bad.wav"
		},
		ScreenDistance=500
	}

This would point the code to load the previous example as this interior's CSequences.