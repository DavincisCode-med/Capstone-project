# Capstone-project
finance 
exports.getAllTransactions = async (req, res, next) => {
  try {
    const page = parseInt(req.query.page) || 1;
    const limit = 10;
    const skip = (page - 1) * limit;

    const transactions = await Transaction.find()
      .skip(skip)
      .limit(limit)
      .populate("sender receiver", "name email");

    res.json(transactions);
  } catch (error) {
    next(error);
  }
};
exports.getAllTransactions = async (req, res, next) => {
  try {
    const page = parseInt(req.query.page) || 1;
    const limit = 10;
    const skip = (page - 1) * limit;

    const transactions = await Transaction.find()
      .skip(skip)
      .limit(limit)
      .populate("sender receiver", "name email");

    res.json(transactions);
  } catch (error) {
    next(error);
  }
};
